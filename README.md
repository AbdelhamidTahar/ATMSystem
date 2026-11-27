# ATM System (C++)

A console-based Automated Teller Machine (ATM) simulation in **C++** featuring client authentication against a flat-file store, quick and custom withdrawals, deposits, balance checks, and persistent balance updates.

## Key Features

* **Authentication (`Login` / `LoadClientInfo` / `FindClientByAccountNumberAndPinCode`):** Validates `AccountNumber` and `PinCode` against records loaded from `Clients.txt` before granting access to the main menu (`CurrentClient`).
* **Quick Withdraw (`ShowQuickWithdrawScreen` / `PerfromQuickWithdrawOption`):** Provides preset withdrawal tiers (`20`, `50`, `100`, `200`, `400`, `600`, `800`, `1000`, plus `[9] Exit`), checks available balance, and persists updated balances to disk.
* **Normal Withdraw (`ShowNormalWithDrawScreen` / `PerfromNormalWithdrawOption`):** Accepts custom amounts in multiples of `5` (`ReadWithDrawAmont`), blocks withdrawals exceeding `CurrentClient.AccountBalance`, and saves changes to `Clients.txt`.
* **Deposit (`ShowDepositScreen` / `PerfromDepositOption`):** Reads a positive deposit amount (`ReadDepositAmount`), updates the matching client's `AccountBalance`, and rewrites `Clients.txt`.
* **Check Balance (`ShowCheckBalanceScreen`):** Displays the active session's `CurrentClient.AccountBalance`.
* **File Persistence & Parsing:** Uses `#//#` as a field delimiter (`SplitString`, `ConvertLinetoRecord`, `ConvertRecordToLine`) to read and overwrite records in `Clients.txt` (`LoadCleintsDataFromFile`, `SaveCleintsDataToFile`).

## Data Format (`Clients.txt`)

Each client record is stored on a single line with fields separated by `#//#`:

```text
AccountNumber#//#PinCode#//#Name#//#Phone#//#AccountBalance
```

Example:

```text
A101#//#1234#//#John Doe#//#0555123456#//#2500.000000
```

## Build & Run

### Windows (Visual Studio / MSVC)
* Open your project solution/source file in Visual Studio and build (`Ctrl + Shift + B`), then run the executable.
* Note that the console UI uses `system("cls")` and `system("pause>0")`, which target Windows command shells.

### Command Line (`g++`)
```bash
g++ -std=c++17 main.cpp -o ATMSystem
./ATMSystem
```
*(Replace `main.cpp` with your `.cpp` filename.)*

## Codebase Observations & Improvement Ideas

* **Input & Type Safety:** Non-numeric input to `cin >> Choice` / `cin >> Amount` or malformed lines in `Clients.txt` can trigger stream fail states or `std::stod` exceptions; adding stream state checks (`cin.clear()`, `cin.ignore()`) and record size validation improves robustness.
* **Logout & Recursion Flow:** Selecting `[5] Logout` calls `Login()` from inside `PerfromMainMenueOption` rather than returning to the login loop, which can grow the call stack across repeated sessions.
* **Cross-Platform Portability:** Replacing `system("cls")` and `system("pause>0")` with portable C++ equivalents makes the code cleaner across Windows and Unix-like terminals.