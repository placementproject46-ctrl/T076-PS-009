# Stock Brokerage Margin, Settlement and Pledge Engine
## Final Capstone Project Submission | BFSI – Capital Markets

[![Java 21](https://img.shields.io/badge/Java-21%20LTS-orange.svg)](https://adoptium.net/)
[![Maven 3.9](https://img.shields.io/badge/Build-Maven%203.9-blue.svg)](https://maven.apache.org/)
[![JUnit 5](https://img.shields.io/badge/Tests-JUnit%205%20(93%20Passing)-brightgreen.svg)](https://junit.org/junit5/)
[![Domain](https://img.shields.io/badge/Domain-BFSI%20Capital%20Markets-purple.svg)]()
[![License](https://img.shields.io/badge/Academic-Capstone-blue.svg)]()

---

## 1. Project Title
**Stock Brokerage Margin, Settlement and Pledge Engine**

## 2. Team ID
**T076**

## 3. Problem Statement ID
**PS-009**

## 4. Project Domain
**BFSI – Capital Markets / Securities Brokerage Infrastructure**

## 5. Team Members
1. **Mohammed Saif** — USN: `1AT24CG049` (Branch: CSD)
2. **Mohanchandra M** — USN: `1AT24CG050` (Branch: CSD)

---

## 6. Project Overview
The **Stock Brokerage Margin, Settlement and Pledge Engine** is a high-performance, command-file-driven backend system engineered to simulate institutional cash-equity operations of an Indian securities broker. Operating in compliance with mandates established by the Securities and Exchange Board of India (SEBI) and major Indian exchanges (NSE/BSE), the platform models multi-client account onboarding, double-entry ledger bookkeeping, real-time order validation precedence, statutory charge calculations, dynamic collateral haircut revaluations, T+1 settlement cycles, and automated risk mitigation via real-time Mark-to-Market (MTM) evaluation and mandatory auto square-offs.

---

## 7. Problem Statement
In securities brokerage operations, processing transactions requires enforcing multiple overlapping regulatory, accounting, and risk policies in sub-millisecond timeframes. Academic systems frequently omit critical production constraints: multi-tier statutory fees (STT, stamp duty, turnover fees, GST), double-entry ledger balancing, strict order-validation precedence without fail-fast suppression of other errors, demat holding reservation, rolling settlement queues excluding exchange holidays, and deterministic margin-call auto liquidation. 

Problem Statement **PS-009** requires engineering an auditable, deterministic, command-driven engine that processes chronological market inputs, enforces all regulatory business rules, calculates exact paisa amounts without floating-point drift, and produces reproducible regulatory evaluation reports.

---

## 8. Project Objectives
- **Strict Business Rule Compliance:** Implement and evaluate all SEBI-specified trading, margin, and collateral rules without early termination, reporting all applicable failure rule IDs.
- **Double-Entry Financial Integrity:** Maintain an immutable ledger where all fund transfers, trade debits, trade credits, statutory charges, square-off penalties, and interest charges are balanced.
- **Exact Monetary Precision:** Strictly enforce `BigDecimal` with `RoundingMode.HALF_UP` (scale 2) across all trade values, margins, and charges, eliminating binary floating-point representation anomalies.
- **Statutory Charges Engine:** Compute Brokerage, STT, Exchange Turnover Fees, SEBI Turnover Fees, Stamp Duty, and 18% GST with exact regulatory formulas and paisa rounding.
- **Risk & Settlement Orchestration:** Deliver T+1 settlement with 80% same-day credit, dynamic collateral haircuts (Groups A, B, C), real-time MTM monitoring with 80% equity breach square-off, and mandatory 15:20 auto square-off (+₹50 penalty).
- **100% Automated Test Verification:** Guarantee zero regressions through 93 automated unit, integration, and edge-case tests.

---

## 9. Technologies Used
- **Core Platform:** Java 21 LTS (`21.0.13+9`)
- **Build & Dependency Management:** Apache Maven 3.9.6
- **Test Automation:** JUnit 5 Jupiter (`5.10.2`), JUnit Platform (`1.10.2`)
- **Arithmetic Engine:** `java.math.BigDecimal`, `java.math.RoundingMode`
- **Data Persistence:** In-Memory Relational Repositories (`Map`, `List`, `AtomicLong`)
- **I/O & Parsing:** Java Standard Library NIO (`java.nio.file.Files`, `java.nio.file.Path`, `BufferedReader`)
- **Documentation & Reporting:** Pure Java ISO-compliant PDF Generator, Markdown, CSV

---

## 10. System Architecture

The engine adheres to Clean Architecture and Domain-Driven Design (DDD):

```
+----------------------------------------------------------------------------------------------------+
|                                Command Line Interface / Main Runner                                |
|           [--demo] Happy Path Demo  |  [--commands <file>] Batch  |  [--interactive] Shell         |
+----------------------------------------------------------------------------------------------------+
                                                  |
                                                  v
+----------------------------------------------------------------------------------------------------+
|                                          BrokerageEngine                                           |
+----------------------------------------------------------------------------------------------------+
         |                                       |                                      |
         v                                       v                                      v
+------------------------+             +------------------------+            +-----------------------+
| InputValidationService |             | OrderValidationService |            | OrderExecutionService |
| - Syntax & token count |             | - Strict Precedence:   |            | - Delivery routing    |
| - Timestamp parsing    |             |   1. Holdings check    |            | - Intraday routing    |
| - Market holiday check |             |   2. Margin (50:50)    |            | - Contract notes      |
| - Symbol & Client check|             |   3. Price band (+-10%)|            | - Double-entry ledger |
+------------------------+             +------------------------+            +-----------------------+
                                                 |                                      |
                      +--------------------------+-----------------------+              |
                      |                          |                       |              |
                      v                          v                       v              v
            +--------------------+     +--------------------+  +--------------------+   |
            |   MarginService    |     |  SettlementService |  |   IntradayService  |<--+
            | - Delivery (100%)  |     | - T+1 queue        |  | - Short selling    |   |
            | - Intraday (20%)   |     | - 80% same-day cred|  | - Real-time MTM    |   |
            | - Haircuts (10/25) |     | - Holiday rolling  |  | - 80% margin call  |   |
            | - 50:50 Collateral |     | - Demat delivery   |  | - 15:20 square-off |   |
            +--------------------+     +--------------------+  +--------------------+   |
                      |                          |                       |              |
                      v                          v                       v              v
+----------------------------------------------------------------------------------------------------+
|                                    REPOSITORIES & LEDGER (Double Entry)                            |
|  ClientRepository  |  ScripRepository  |  StockPriceRepository  |  HolidayRepository  |  OrderRepo |
|  LedgerRepository (Immutable journal, Daily 0.05% negative interest calculation)                  |
+----------------------------------------------------------------------------------------------------+
```

---

## 11. Major Modules
- **`edu.atria.capstone.model`**: Domain entities representing clients, holdings, scrips, prices, orders, contract notes, ledger entries, settlement obligations, and intraday positions.
- **`edu.atria.capstone.repository`**: In-memory high-speed repositories with concurrent indexing and lookup abstractions.
- **`edu.atria.capstone.service`**: Specialized business service layer:
  - `ChargeCalculationService`: Regulatory statutory fee computation.
  - `MarginService`: Initial margins, collateral valuation, and 50:50 rule.
  - `SettlementService`: T+1 queue, holiday rolling, and 80% same-day proceeds.
  - `IntradayService`: Intraday position tracking, short selling, real-time MTM, and 15:20 square-off.
  - `InterestCalculationService`: Daily simple interest accrual on debit balances.
  - `AuctionSettlementService`: Short delivery auction resolution at close + 20%.
  - `InputValidationService`: Command gateway pre-validating syntax, data types, and holiday calendars.
  - `OrderValidationService`: Multi-rule order precedence validator.
  - `OrderExecutionService`: State mutation, ledger posting, and contract note emission.
  - `ReportService`: Evaluation CSV report generation and terminal statements.
- **`edu.atria.capstone.loader`**: CSV dataset loader.
- **`edu.atria.capstone.engine`**: Execution orchestrator and happy-path demonstrator.
- **`edu.atria.capstone.util`**: Pure Java ISO-compliant PDF documentation generator.

---

## 12. Features Implemented
1. **Multi-Client Demat & Cash Management:** Separate tracking of free cash, demat total holdings, pledged holdings, and free holdings.
2. **Double-Entry Auditable Ledger:** Sequential, immutable journal entries for every financial debit and credit.
3. **Multi-Failure Error Reporting:** Validations do not stop on first failure; all non-compliant rule IDs are reported simultaneously.
4. **T+1 Rolling Settlement:** Automated settlement queue rolling delivery obligations across calendar dates while excluding weekends and holidays.
5. **80% Same-Day Credit Rule:** 80% of net delivery sell proceeds are available on trade date $T$ for purchasing new positions; 20% locks until T+1.
6. **Demat Pledging & Dynamic Haircuts:** Collateral valuation across Group A (10%), Group B (25%), and Group C (100% haircut). Dynamic recalculation on `RETAG` or price updates.
7. **SEBI 50:50 Margin Rule:** Intraday orders require at least 50% cash; collateral cannot satisfy more than 50% of the margin requirement.
8. **Intraday Short Selling:** Unbacked intraday selling tracked via negative net quantity with profit realized on market decline.
9. **Real-Time MTM Risk Square-Off:** Automatically squares off largest open position if client available equity drops below 80% of required margin.
10. **Deterministic Tie-Breaking:** Positions with identical market value are squared off by lower `openingOrderId` / earlier timestamp.
11. **Mandatory 15:20 Auto Square-Off:** Closes all active intraday positions at 15:20:00 and assesses a ₹50 administrative penalty.
12. **Overnight Negative Ledger Interest:** Accrues 0.05% daily simple interest on debit balances starting the next business day.
13. **Auction Settlement for Short Delivery:** Defaults resolved via auction at closing price plus 20% penalty.
14. **Centralized Input Validation:** Intercepts and rejects malformed tokens, bad timestamps, and holiday transactions.

---

## 13. Business Rules
| Rule Code | Rule Description | Implementation Method |
|:---|:---|:---|
| `BR-REG-001..004` | Client registration, unique PAN/ID, non-negative cash | `ClientRepository.save` |
| `BR-LED-001..002` | Immutable ledger, double-entry debit/credit | `OrderExecutionService` |
| `BR-LED-003` | Daily 0.05% negative ledger balance interest | `InterestCalculationService` |
| `BR-PLG-001..005` | Haircuts (A=10%, B=25%, C=100%), dynamic revaluation, holiday rejection | `MarginService`, `PledgeGroup` |
| `BR-ORD-001..004` | Client, scrip existence, positive quantity, positive price | `OrderValidationService` |
| `BR-ORD-005` | 100% Delivery / 20% Intraday margin, 50:50 cash-collateral rule | `MarginService`, `OrderValidationService` |
| `BR-ORD-006` | Free holdings check: $\text{Free} = \text{Total} - \text{Pledged} - \text{SoldToday}$ | `SettlementService`, `OrderValidationService` |
| `BR-ORD-007` | Price band validation: $\pm 10.00\%$ of previous close | `OrderValidationService` |
| `BR-ORD-008..009` | Strict precedence (1. Holdings -> 2. Margin -> 3. Price-band) & report all rule IDs | `OrderValidationService` |
| `BR-SET-001..002` | T+1 delivery settlement queue, holiday/weekend exclusion | `SettlementService` |
| `BR-SET-003` | Short delivery auction @ close + 20% penalty | `AuctionSettlementService` |
| `BR-SET-004` | 80% same-day delivery sell proceeds usability | `SettlementService` |
| `BR-INT-001..002` | 20% margin intraday, short selling permitted | `IntradayService` |
| `BR-INT-003..004` | Real-time MTM evaluation, 80% breach square-off & tie-breaker | `IntradayService` |
| `BR-INT-005` | 15:20 mandatory square-off + ₹50 penalty | `IntradayService` |
| `BR-CHG-001..006` | Brokerage, STT, Exchange fee, SEBI turnover, Stamp duty, 18% GST | `ChargeCalculationService` |
| `BR-VAL-001` | Centralized gateway validation | `InputValidationService` |

---

## 14. Project Directory Structure
```
T076-PS-009/
├── README.md                                  # Complete project documentation
├── pom.xml                                    # Maven configuration
├── .gitignore                                 # Git ignore rules
├── FINAL_SUBMISSION_CHECKLIST.md              # Academic submission checklist
├── data/
│   └── official_sample_data/                  # Official sample CSV datasets & commands.txt
├── demo/
│   ├── 5_Minute_Demo_Script.md                # Timed 5-minute presenter script
│   └── Demo_Video_Link.md                     # Demonstration video link & metadata
├── docs/
│   ├── Design_Document.pdf                    # Complete 36-section design specification PDF
│   ├── Decision_Log.md                        # Architecture & business decision records (ADR-001 to ADR-020)
│   ├── Business_Rule_Traceability.md          # Business rule mapping matrix
│   ├── Testing_Report.md                      # Automated test suite verification report
│   └── Architecture/                          # Week 1 design documents & architecture assets
├── reports/
│   └── sample_reports/                        # Generated evaluation CSV reports
│       ├── order_decisions.csv
│       ├── contract_notes.csv
│       ├── eod_report.csv
│       └── holdings_report.csv
├── screenshots/
│   ├── README.md                              # Screenshot guide & terminal proof
│   └── project_screenshots/                   # Captured application execution screenshots
└── src/
    ├── main/java/edu/atria/capstone/           # Main source code
    └── test/java/edu/atria/capstone/service/   # 19 automated JUnit 5 test classes
```

---

## 15. Installation Requirements
- **Operating System:** Windows 10/11, macOS, or Linux
- **Java:** JDK 17 or higher (tested on OpenJDK 21 LTS)
- **Maven:** Apache Maven 3.8 or higher
- **Disk Space:** ~50 MB

## 16. Java Installation Instructions
1. Download OpenJDK 21 from [Adoptium Temurin](https://adoptium.net/).
2. Install and set `JAVA_HOME` environment variable to your JDK installation path.
3. Verify installation:
   ```powershell
   java -version
   ```

## 17. Maven Requirements
1. Download Apache Maven from [maven.apache.org](https://maven.apache.org/).
2. Add Maven `bin/` directory to your system `PATH`.
3. Verify installation:
   ```powershell
   mvn -version
   ```

## 18. How to Clone the Repository
```powershell
git clone https://github.com/placementproject46-ctrl/T076-PS-009.git
cd T076-PS-009
```

---

## 19. How to Run the Project

### A. Run Core Demonstration Flow (`--demo`)
Executes the happy-path trade demonstration covering client onboarding, order execution, charges, and settlement:
```powershell
mvn clean compile
mvn exec:java -Dexec.args="--demo"
```
Or directly using the packaged JAR:
```powershell
java -jar target/stock-brokerage-engine-1.0.0.jar --demo
```

### B. Run Interactive Shell (`--interactive`)
Provides an interactive command prompt to query client balances, view holdings, and execute trades manually:
```powershell
java -jar target/stock-brokerage-engine-1.0.0.jar --interactive
```

---

## 20. How to Run the Tests
Execute the complete automated test suite (93 tests across 19 test classes):
```powershell
mvn clean test
```

---

## 21. How to Process the Official Sample Data
Execute the complete official batch command stream (`commands.txt`):
```powershell
java -jar target/stock-brokerage-engine-1.0.0.jar --commands data/official_sample_data/commands.txt
```
This automatically updates all account ledgers and generates all 4 evaluation CSV reports in `reports/sample_reports/` and `output/`.

---

## 22. Input Command Format
Commands are pipe-delimited (`|`):
- `ORDER|<order_id>|<timestamp>|<client_id>|<symbol>|<side>|<product>|<qty>|<price>`
- `PLEDGE|<req_id>|<timestamp>|<client_id>|<symbol>|<qty>`
- `UNPLEDGE|<req_id>|<timestamp>|<client_id>|<symbol>|<qty>`
- `FUNDS_IN|<req_id>|<timestamp>|<client_id>|<amount>`
- `RETAG|<req_id>|<symbol>|<new_group>`
- `PRICE_UPDATE|<timestamp>|<symbol>|<price>`
- `SETTLE|<date>`
- `INTRADAY_SQUARE_OFF|<timestamp>`
- `EOD|<date>`

---

## 23. Generated Reports
Executing the batch command stream generates four evaluation CSV files:
1. **`reports/sample_reports/order_decisions.csv`**: Contains order evaluations, statuses (`ACCEPTED`/`REJECTED`), rule IDs, required margins, and available funds.
2. **`reports/sample_reports/contract_notes.csv`**: Full regulatory fee breakdown per trade (Brokerage, STT, Exchange fee, SEBI fee, Stamp duty, GST, penalties).
3. **`reports/sample_reports/eod_report.csv`**: End-of-day balances, collateral values, intraday MTM, usable margins, and overnight interest.
4. **`reports/sample_reports/holdings_report.csv`**: Client demat portfolios, total quantities, pledged quantities, and market valuations.

---

## 24. Testing and Validation
- **Test Framework:** JUnit 5 Jupiter (`5.10.2`)
- **Total Tests:** 93 automated tests
- **Passing Tests:** 93 (100% pass rate)
- **Execution Time:** ~4.8 seconds
- **Test Matrix Details:** See [`docs/Testing_Report.md`](file:///c:/Users/mohan/Downloads/ATRIA/docs/Testing_Report.md)

---

## 25. Edge Cases Covered
All 8 mandatory edge cases (`EC-01` to `EC-08`) are fully automated in `EdgeCaseTest.java`:
- **EC-01 (Friday Sell Proceeds):** 80% of net delivery sell proceeds are usable on Friday; 20% locked until Monday T+1 pay-in.
- **EC-02 (50:50 Margin Rule):** Order requiring ₹1,00,000 margin with ₹40,000 cash and ₹90,000 collateral is rejected (cash < 50%).
- **EC-03 (15:20 Auto Square-Off):** Intraday position entered at 15:19:59 is closed at 15:20:00 with ₹50 penalty on contract note.
- **EC-04 (Dynamic Haircut Recalculation):** Stock re-tagged from Group A (10% haircut) to Group C (100% haircut) immediately drops collateral value to zero.
- **EC-05 (Price Band Boundaries):** Orders at ±10% are valid; orders at ±10.01% are rejected with `BR_VAL_007`.
- **EC-06 (Negative Ledger Balance):** Account with negative balance incurs 0.05% daily simple interest from the next business day.
- **EC-07 (Market Holiday Guard):** PLEDGE or ORDER command on market holidays is intercepted and rejected early.
- **EC-08 (MTM Square-Off Tie-Breaker):** Two positions with tied market values breach 80% equity; position with lower `openingOrderId` is closed first.

---

## 26. Design Document Link
- **PDF Specification:** [`docs/Design_Document.pdf`](file:///c:/Users/mohan/Downloads/ATRIA/docs/Design_Document.pdf) *(Exhaustive 36-section design specification)*

## 27. Decision Log Link
- **Architecture Decision Records:** [`docs/Decision_Log.md`](file:///c:/Users/mohan/Downloads/ATRIA/docs/Decision_Log.md) *(20 formal decisions: ADR-001 to ADR-020)*

## 28. Demo Video Link
-https://drive.google.com/drive/folders/1ieAQ-9zAhgFbQR6yhEiI8nj1yq9gzWrQ
## 29. Known Limitations
- In-memory state: Database state resets upon process termination.
- Single-threaded execution: Command file stream is processed sequentially (as required by trade chronological ordering).
- Order Book Depth: Orders are executed against simulated market prices (LTP) rather than matching against a multi-tier central limit order book (CLOB).
- Product scope: Cash equity segment only (Futures & Options SPAN margin is not modeled).

---

## 30. Future Enhancements
- Integration with PostgreSQL / CockroachDB for multi-region transactional persistence.
- Spring Boot REST and WebSocket API for institutional order routing and streaming trade feeds.
- Real-time FIX 4.4 / 5.0 protocol gateway integration.
- Equity Derivatives (F&O) SPAN and Exposure margin computation module.
