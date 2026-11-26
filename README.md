# Automated Testing of SauceDemo Shopping Cart using Selenium IDE

**Name:** Lakshya Markande  **UID:** 24BCS10036
**Subject:** Software Testing – B.E. Computer Science and Engineering, Chandigarh University

## About the project
This project tests the shopping cart journey of the practice website
[SauceDemo](https://www.saucedemo.com) (login, products, cart, checkout, order, menu) using
**Selenium IDE 4.1.0-beta.3** (desktop application, macOS). 72 test cases were designed, scripted
and executed, and all 72 passed in the final run.

## Repository contents
| Folder / file | Description |
|---|---|
| `Selenium_IDE_Project/SauceDemo_Cart_Automation.side` | Selenium IDE project: 72 tests, 8 module suites and 1 full-regression suite |
| `Test_Cases/SauceDemo_Test_Cases_Results.xlsx` | All 72 test cases with steps, expected result, actual result and status |
| `Project_Report/` | Final project report |
| `Screenshots/` | Screenshots of the test execution |

## Test summary
| Module | Suite | Test cases |
|---|---|---|
| M1 Login | Login_Suite | 11 |
| M2 Product Listing and Sorting | Products_Suite | 10 |
| M3 Shopping Cart | Cart_Suite | 16 |
| M4 Checkout: Your Information | Checkout_Info_Suite | 9 |
| M5 Checkout: Overview and Totals | Checkout_Overview_Suite | 8 |
| M6 Order Completion | Order_Completion_Suite | 5 |
| M7 Menu, Navigation and Session | Navigation_and_Session_Suite | 9 |
| M8 Other Demo Users (exploratory) | Other_Users_Suite | 4 |
| **Total** | Full_Regression_All_Tests | **72** |

## How to run
1. Install Selenium IDE from the [GitHub releases page](https://github.com/SeleniumHQ/selenium-ide/releases)
   (the macOS `.dmg` file). If macOS blocks it, use System Settings → Privacy & Security → Open Anyway.
2. Open Selenium IDE and choose **Open an existing project**, then select `SauceDemo_Cart_Automation.side`.
3. Open the **Suites** tab, choose a suite (or `Full_Regression_All_Tests`) and click **Run all tests in suite**.
4. Close any old playback window first and do not click inside the playback window during the run.

## Test data
SauceDemo publishes its demo accounts on its login page: `standard_user`, `locked_out_user`,
`problem_user`, `performance_glitch_user`, `error_user`; the password for all users is `secret_sauce`.
No real personal data is used.
