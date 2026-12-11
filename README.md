# Automation Exercise – Selenium Test Automation (Java)

Automated UI tests for https://automationexercise.com, built with **Java 17+, Selenium 4, TestNG and Maven**, using the **Page Object Model**.
They automate a part of my manual test suite (167 manual test cases). Coverage is tracked in the manual workbook (sheet 'Automation Coverage'): 15 cases fully and 4 partially automated so far.

## Structure
```
src/test/java/com/esraa
├── base/BaseTest.java        browser set-up / tear-down, screenshot on failure
├── pages/                    Page Objects (BasePage, HomePage, AuthPage, ContactPage)
└── tests/                    HomeNavigationTest, AuthTest, ContactAndSubscriptionTest
testng.xml                    suite definition
```

## What is covered
| Area | Automated checks |
|---|---|
| Home & navigation | page loads, sidebar, 8 brands, featured items, guest menu, all menu links, logo |
| Registration / Login | register a new user, verify "Logged in as", logout, login again, delete account, invalid login, existing e-mail rejected |
| Contact Us | fill the form, attach a file, accept the confirm dialog, success message |
| Subscription | subscribe from the home-page footer |

Each test's `description` carries the matching manual test-case ID (e.g. `TC-HOME-08`).

## Run
Requirements: JDK 17+, Maven, Google Chrome (Selenium Manager downloads the driver automatically).
```
mvn clean test                    # with a visible browser
mvn clean test -Dheadless=true    # headless
```
Run everything in order with one command: `run_all.bat` (Windows) or `./run_all.sh` (add `headless` for no browser window). The order is defined in `testng.xml`; in IntelliJ you can also right-click `testng.xml` > Run.

Screenshots of failed tests are saved to `target/screenshots/`. TestNG report: `target/surefire-reports/`.

## Design notes
- Explicit waits only (no `Thread.sleep`, no implicit waits).
- Every registration uses a unique e-mail generated from the current time.
- Tests that create an account delete it at the end.

## Results

Latest full run (2026-12-11, Chrome 159, `testng.xml`): **101 test runs, 87 passed, 14 failed, 0 skipped.**

| Group | Tests | Notes |
|---|---|---|
| Real site defects, confirmed manually | 3 | spaces around the search keyword (BUG-001), spaces-only name accepted (BUG-002), upper-case e-mail rejected at login (BUG-003) |
| Needs a manual check | 1 | cart page after quantity 1.5 (TC-CRT-14) |
| Timeouts / setup steps, passed in earlier runs | 10 | ads were ruled out as the cause; still under investigation; screenshots in `target/screenshots` |

BUG-001, BUG-002 and BUG-003 were reproduced by hand on 2026-12-11.
