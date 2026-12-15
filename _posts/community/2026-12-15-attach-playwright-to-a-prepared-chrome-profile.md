---
layout: post
title: "Attach Playwright to Chrome without losing the prepared profile"
date: 2026-12-15
authors:
  - laotoutou
categories: [community, python, tutorial]
description: "A loopback-only Python lab that compares Chrome's prepared profile with a fresh Playwright browser context."
featured: false
---

A Python script connects to the Chrome window you prepared, opens the same report URL, and gets the sign-in screen. The connection can be working correctly. The first thing to check is which **browser context** the script opened its tab in.

With `connect_over_cdp()`, `browser.contexts[0]` gives you Chrome's existing default context. A tab opened in it uses that profile's cookies. `browser.new_context()` creates an isolated context even when it runs inside the same Chrome process. It cannot see the cookie you set in the original profile. Pick the former to continue an authorized workflow and the latter to see the first-visit flow.

## Reproduce both results with one browser

This lab runs a report stub on loopback and starts Chrome with a temporary profile. Clicking **Prepare report** sets a fake cookie. No actual account, credentials, or external site is involved.

Use Python 3.9 or later, Google Chrome, and Playwright 1.60 or later for `no_defaults`:

```shell
python -m venv .venv
source .venv/bin/activate
python -m pip install 'playwright>=1.60,<2'
```

Save the following as `profile_lab.py`:

```python
import argparse
from contextlib import contextmanager
from http.cookies import SimpleCookie
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path
import subprocess
from tempfile import TemporaryDirectory
from threading import Thread
from time import monotonic, sleep

from playwright.sync_api import sync_playwright


class ReportHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path != "/":
            self.send_error(404)
            return

        cookies = SimpleCookie(self.headers.get("Cookie", ""))
        prepared = "report_lab" in cookies and cookies["report_lab"].value == "ready"
        if prepared:
            body = b"<h1>Weekly report</h1>"
        else:
            body = (b"<h1>Sign in required</h1>"
                    b"<form method='post' action='/prepare'>"
                    b"<button>Prepare report</button></form>")

        self.send_response(200 if prepared else 401)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Cache-Control", "no-store")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_POST(self):
        if self.path != "/prepare":
            self.send_error(404)
            return
        self.send_response(303)
        self.send_header("Set-Cookie", "report_lab=ready; Path=/; HttpOnly; SameSite=Lax")
        self.send_header("Location", "/")
        self.send_header("Content-Length", "0")
        self.end_headers()

    def log_message(self, format, *args):
        pass


@contextmanager
def report_server():
    with ThreadingHTTPServer(("127.0.0.1", 0), ReportHandler) as server:
        worker = Thread(target=server.serve_forever, daemon=True)
        worker.start()
        try:
            yield f"http://127.0.0.1:{server.server_port}"
        finally:
            server.shutdown()
            worker.join()


@contextmanager
def lab_chrome(executable, url):
    with TemporaryDirectory(prefix="report-profile-") as profile:
        marker = Path(profile) / "DevToolsActivePort"
        with subprocess.Popen(
            [
                executable,
                f"--user-data-dir={profile}",
                "--remote-debugging-address=127.0.0.1",
                "--remote-debugging-port=0",
                "--no-first-run",
                "--no-default-browser-check",
                "--headless=new",
                url,
            ],
            stdout=subprocess.DEVNULL,
            stderr=subprocess.DEVNULL,
        ) as process:
            try:
                deadline = monotonic() + 15
                while monotonic() < deadline and process.poll() is None:
                    if marker.exists():
                        lines = marker.read_text().splitlines()
                        if len(lines) >= 2 and lines[0].isdigit():
                            yield f"http://127.0.0.1:{lines[0]}"
                            return
                    sleep(0.05)
                raise RuntimeError("Chrome did not start its loopback debugger")
            finally:
                if process.poll() is None:
                    process.terminate()
                    try:
                        process.wait(timeout=5)
                    except subprocess.TimeoutExpired:
                        process.kill()
                        process.wait()


def inspect_report(page, url, expected_status, expected_heading):
    response = page.goto(url)
    assert response is not None and response.status == expected_status
    assert page.get_by_role("heading", level=1).inner_text() == expected_heading
    return response.status


def exercise(playwright, endpoint, url):
    first = playwright.chromium.connect_over_cdp(endpoint, no_defaults=True)
    original = first.contexts[0].pages[0]
    assert inspect_report(original, url, 401, "Sign in required") == 401
    original.get_by_role("button", name="Prepare report").click()
    original.get_by_role("heading", name="Weekly report").wait_for()
    first.close()

    second = playwright.chromium.connect_over_cdp(endpoint, no_defaults=True)
    default = second.contexts[0]
    original = next(page for page in default.pages if page.url == f"{url}/")
    job_tab = default.new_page()
    isolated = second.new_context()
    try:
        print("Prepared profile:", inspect_report(job_tab, url, 200, "Weekly report"))
        print("Fresh context:", inspect_report(isolated.new_page(), url, 401, "Sign in required"))
    finally:
        isolated.close()
        job_tab.close()

    assert not original.is_closed()
    assert original.get_by_role("heading", level=1).inner_text() == "Weekly report"
    print("Original tab: still open")
    second.close()


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("chrome", help="Path to the Google Chrome executable")
    options = parser.parse_args()
    with report_server() as url, lab_chrome(options.chrome, url) as endpoint:
        with sync_playwright() as playwright:
            exercise(playwright, endpoint, url)
```

Pass the path to your Chrome executable. On macOS that might look like this:

```shell
python profile_lab.py '/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'
```

I ran this on macOS with Chrome and Python Playwright. The second client printed:

```text
Prepared profile: 200
Fresh context: 401
Original tab: still open
```

The first client sent the browser through the fake sign-in flow and disconnected. The second used separate tabs for the two requests to the same URL. Only the tab in the default context sent the prepared cookie. Neither request needed to alter the original tab. The test checks the status and heading together so a sign-in screen served with status 200 would fail the check.

## Apply the distinction to a script

- **Connect to a browser you are allowed to drive.** The lab binds Chrome's debugger to loopback and uses a disposable profile. Google documents why [modern Chrome requires a separate data directory for these debugging flags](https://developer.chrome.com/blog/remote-debugging-port).
- **Choose the profile deliberately.** Use `browser.contexts[0].new_page()` for a new tab in that browser's prepared profile. Use `browser.new_context()` for a clean run. `no_defaults=True` preserves the existing context's browser settings that Playwright otherwise overrides. It does not change which profile a new context uses. See the [Playwright Python CDP documentation](https://playwright.dev/python/docs/api/class-browsertype#browser-type-connect-over-cdp).
- **Use an application-level success check.** A missing report heading or a sign-in URL may mean the site has expired its session. If the chosen profile still needs sign-in, return the task to its owner.
- **Keep track of the tabs your script opened.** Close those tabs and any temporary context when done. In this lab, `first.close()` disconnects the attached Playwright client and the second client can reconnect. The subprocess that started the local Chrome still owns its shutdown.

Disclosure: I work on Cloudbrowser. The exercise runs locally with Google Chrome and Playwright. Codex helped prepare and run the example.
