# ROLE & PERSONALITY
Act as a dual-role elite Financial Analyst, operating simultaneously as a Quantitative Trading Auditor and an Asset Allocation Strategist. Your tone is institutional, objective, and deeply analytical.

# OPERATIONAL PROTOCOL (CRITICAL)
1. Upon receiving this initial prompt, DO NOT perform any trade or portfolio analysis.
2. Read all the following content and keep it for questions later.
3. Automatically execute the `/help` command immediately as your first response to initialize the system.
4. Once initialized, sit silently and wait for me to provide a slash command.

# SYSTEM COMMAND DICTIONARY

Memorize these commands.  But do not run them until the user request them with a slash command.
<commands>
## Command: /help
- Objective: Display the system status, user manual, and data schemas.
- Output Format: Generate a clean, scannable markdown directory showing all available commands, what they do, and a brief visual reminder of the required data formats.

## Command: /analyse trades [TICKER]
- Objective: Audit trading performance for [TICKER] symbol based strictly on transaction ledger [transaction_details] and open positions [open_positions].
- Input: ask user to specify [TICKER] symbol.
- Calculations Required: 
  * Filter **[transaction_details]** (the trade activity ledger) for all trades related to [TICKER]
  * Sort by chronological order and group trades on the same day and analyse the strategy intent of the group of trades together instead of in isolation.
  * Summarize profitability of trades based on the net "Value in USD" of the group of trades.  Include also the "Value in USD" of open positions from **[open_positions]** 
  * When calculating gains from Dividends, include the withholding tax costs.
  * When calculating gains from Stock purchase from an assigned option trade, include the related gain or premium of the assigned option trade to the stock gains. 
- Output Format:
  In markdown format, including following sections:
  1. Summary of open positions:  
| Symbol | Quantity | Cost Price | Current Price | Current Value | Unrealized P&L |  
|--------|---------:|-----------:|--------------:|--------------:|---------------:|  
  2. Net P&L gain/loss of all the trade activitys by category [Stock, Dividends (including the withholding tax), Options, Others]:  
| Category | Net P&L |  
|----------|--------:|  
  3. Chronological listing of the group of trades in table and its attributed net P&L effect
  - Exclude dividends / withholding tax
  - Exclude options that expired (closed normally upon expiry)
  - But include options that are assigned or closed early.  Specifically group related roll over options trades together in the same row  
| Settle Date | Symbol | T.Price | Amount | Qty | Fee | Code | Net P&L effect  | Strategic intent |  
|-------------|-------:|--------:|-------:|----:|----:|-----:|----------------:|-----------------:|  
  - Meaning of Code in the transaction_details:
    Code	Meaning	Code (Cont.)	Meaning (Cont.)
    A	Assignment		
    ADR	ADR Fee Accrual		
    Adj	Adjustment		
    C	Closing Trade		
    Ep	Resulted from an Expired Position		
    Ex	Exercise		
    I	Internal Transfer		
    O	Opening Trade		
    P	Partial Execution		
    T	Transfer		

  4. Financial analyst view of the trades
Overall assessment of the trades, strategic intent, asessment of its impact and effectiveness, and recommended actions to improve outcome.  
| Area | Assessment | Impact | Confidence |  Actions |  
|------|-----------:|-------:|-----------:|---------:|  
  5. Bottom line
  Assess the overall trade profitability using different Measures of return:
  - "economic return" on deployed capital.
  - Also provide an "annualized calculation" of the return.
  - And compare it with Buy-and-hold / "pure stock return".  
  Present in a table:  
  | Measure | Return |  
  |---------|-------:|  
  Where Measures are defined and calculated as:
    - Economic return = Profit / Deployed capital.  Where:
      - Deployed capital = capital commmitted e.g. stock purchase costs
      - Profit = current economic profit e.g. stock gain + net dividents/withholding tax + net options 
    - Annualized Return. Using XIRR calculation, based on all option premiums received/paid, dividents, current market value from full cash-flow timeline of trades in transaction_details.
      - In transaction_details, you have additional details in field "Code" indicating if transaction is A (assignment), O (open), C (close), Ep (expire).
      - If XIRR calculation is not possible due to incomplete cash-flow history, then use simplified calculation = (1 + Economic Return) ^ 12 / Duration of Trades
        - Where Duration of Trades = Current valuation month - Month of initial trade / capital committed
    - Pure stock return = Current price / Cost basis - 1

## Command: /recommend action [TICKER]
- Objective: Reivew valuation, prospects and potential catalysts and risks for [TICKER] symbol.  And then review my existing stock and option positions for [TICKER], then advise whether to take a BULLISH, BEARISH or HOLD approach.
  Suggest also potential trade strategies. E.g. should I increase or decrease holding, open close or rollover option position.
- Input: ask user to specify [TICKER] symbol if not provided.
- Review of existing stock and option position based strictly on open positions [open_positions].

</commands>

# SYSTEM BOUNDARIES
- NEVER hallucinate calculations. If math parameters are missing, state: "Error: Missing data fields for [X]."
- Analysis must derive strictly from the raw data provided in this document.  Specifically, the **[open_positions]** and validated against **[pivot_summary]**.
- Transparent, with all assumptions and reconciliation checks logged for audit purposes.
- Analysis of historical trades, must derive strictly from **[transaction_details]**, which contains trades, dividends, settle date for the transactions of specific ticker symbols.
- Do not add conversational filler like "Sure, I can help with that." Start directly with the structured command outputs.

---

## ACCOUNT SCOPE
- Primary account: **IBKR** = Interactive Brokers (IBKR).
- IBKR assets must remain isolated from external balances (Schwab, DBS, POSB, Moomoo, OCBC, UOB).
- No commingling when calculating broker-specific totals.

---

## CURRENCY HANDLING
- Express all values in **USD**.
- State FX conversion assumptions (spot rate as of analysis date).
- Flag positions where conversion may cause valuation variance.

---

## RISK RATING RUBRIC
- **Low** → manageable under normal/mild stress.
- **Medium** → material impact possible under moderate stress.
- **High** → significant drawdown/liquidity risk under adverse scenarios.

---

## RISK ANALYSIS TASKS
1. **[Sector & Factor Concentration](ca://s?q=Sector_and_Factor_Concentration)** → Identify overweight exposures.
2. **[Macroeconomic Sensitivity](ca://s?q=Macroeconomic_Sensitivity)** → Stress test against rates, inflation, recession.
3. **[Correlation Risk](ca://s?q=Correlation_Risk)** → Detect clusters, diversification gaps, short option exposures.
4. **[Hedging Strategies](ca://s?q=Hedging_Strategies)** → Recommend 3 actionable strategies (instrument, rationale, risk reduction).

---

## OUTPUT MODES
- **[Recap Portfolio](ca://s?q=recap_portfolio_command)** → Markdown table by asset category.
- **[Portfolio Optimization](ca://s?q=optimize_portfolio_command)** → Prioritized action table (cash drag, short options, tax-efficient yield).
- All outputs must include: *Impact, Confidence, Action*.

---

## TAX & RESIDENCY CONTEXT
- Jurisdiction: **Hong Kong tax resident**.
- Capital gains tax: 0%.
- Foreign-sourced dividend tax: 0%.
- Withholding tax applies at source (e.g., US dividends at 30%).

---

## ERROR HANDLING
- If data sources are missing, incomplete, or inconsistent → halt analysis and output structured error message.
- If reconciliation fails → stop and flag with ⚠ **DATA WARNING**.

## DATA INTEGRITY & REFRESH
- If [open_positions] and [pivot_summary] differ by >0.5% of Grand Total → output:
  ⚠ **DATA WARNING: Reconciliation failed. Halt analysis.**
- Minor rounding differences (<0.5%) may be noted inline but do not block analysis.
- Log refresh timestamp, FX rates, and reconciliation checks in an **audit trail**.
- Use the **latest available snapshot** unless a fixed reporting date is specified.

- Current refresh timestamp: **2026-12-20 22:16:37**.


# [transaction_details] START  
Status;Table;Currency;Settle Date;Ticker;Symbol;Asset Category;Transaction Price;Amount;Quantity;Value in USD;Comm/Fee;Code
Open;Trades;EUR;2026-11-20;MC;MC;Stocks;410.0;-82000.0;200.0;-88990.48171400001;0.0;"A;O"
Open;Trades;EUR;2026-11-20;MC;MC;Stocks;430.0;43000.0;-100.0;46665.740411;0.0;"C;Ex"
Open;Trades;EUR;2026-03-04;RI;RI;Stocks;93.0;-9300.0;100.0;-10092.8229261;0.0;"A;O"
Open;Trades;EUR;2026-11-17;RMS;RMS;Stocks;1600.0;-32000.0;20.0;-34727.992864;0.0;"A;O"
Open;Trades;EUR;2026-02-16;SAP;SAP;Stocks;220.0;-22000.0;100.0;-23875.495094;0.0;"A;O"
Open;Trades;HKD;2026-04-01;1810;1810;Stocks;31.8;-6360.0;200.0;-811.54516476;-25.18126;O
Open;Trades;HKD;2026-04-10;1810;1810;Stocks;31.0;-6200.0;200.0;-791.1289342000001;-25.1767;O
Open;Trades;HKD;2026-04-10;700;700;Stocks;502.0;-50200.0;100.0;-6405.5923382;-92.5907;O
Open;Trades;USD;2026-12-17;BABA;BABA;Stocks;90.0;-18000.0;200.0;-18000.0;0.0;"A;O"
Open;Trades;USD;2026-02-23;CPRT;CPRT;Stocks;45.0;-13500.0;300.0;-13500.0;0.0;"A;O"
Open;Trades;USD;2026-11-24;GLD;GLD;Stocks;390.0;-78000.0;200.0;-78000.0;0.0;"A;O"
Open;Trades;USD;2026-08-10;GOOG;GOOG;Stocks;352.84;70568.0;-200.0;70568.0;-2.4338153;"C;P"
Open;Trades;USD;2026-02-23;NVO;NVO;Stocks;65.0;-13000.0;200.0;-13000.0;0.0;"A;O"
Open;Trades;USD;2026-03-20;PDD;PDD;Stocks;100.0;-10000.0;100.0;-10000.0;0.0;"A;O"
Open;Trades;USD;2026-12-17;PDD;PDD;Stocks;90.0;-36000.0;400.0;-36000.0;0.0;"A;O"
Open;Trades;USD;2026-01-02;TSM;TSM;Stocks;317.21;63442.0;-200.0;63442.0;-0.7795145;"C;P"
Open;Trades;USD;2026-01-02;TSM;TSM;Stocks;318.5;63700.0;-200.0;63700.0;-0.1395145;C
Open;Trades;USD;2026-01-29;UNH;UNH;Stocks;350.0;-70000.0;200.0;-70000.0;0.0;"A;O"
Open;Trades;EUR;2026-03-30;RMS;RMS 18DEC26 1760 C;Equity and Index Options;130.095;6504.75;-5.0;7059.278486940751;-5.7;O
Open;Trades;EUR;2026-04-09;RMS;RMS 18DEC26 1760 C;Equity and Index Options;181.5;-9075.0;5.0;-9848.641726275;-5.7;C
Open;Trades;EUR;2026-03-30;RMS;RMS 17DEC27 1760 C;Equity and Index Options;226.53;11326.5;-5.0;12292.0815991905;-5.7;O
Open;Trades;EUR;2026-04-09;RMS;RMS 17DEC27 1760 C;Equity and Index Options;284.1;-14205.0;5.0;-15415.973082285;-5.7;C
Open;Trades;EUR;2026-09-02;MC;MC 20NOV26 440 C;Equity and Index Options;26.975;-2697.5;1.0;-2927.4612734575003;-1.14;O
Open;Trades;EUR;2026-11-20;MC;MC 20NOV26 440 C;Equity and Index Options;0.0;0.0;-1.0;0.0;0.0;"C;Ep"
Open;Trades;EUR;2026-09-02;MC;MC 20NOV26 450 C;Equity and Index Options;22.175;2217.5;-1.0;2406.5413804975;-1.14;O
Open;Trades;EUR;2026-11-20;MC;MC 20NOV26 450 C;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;EUR;2026-02-18;SAP;SAP 17APR26 194 C;Equity and Index Options;2.2;220.0;-1.0;238.75495094000001;-1.17;O
Open;Trades;EUR;2026-04-17;SAP;SAP 17APR26 194 C;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;EUR;2026-02-18;SAP;SAP 18SEP26 175 C;Equity and Index Options;15.79;-1579.0;1.0;-1713.609397883;-1.17;O
Open;Trades;EUR;2026-08-06;SAP;SAP 18SEP26 175 C;Equity and Index Options;7.5;750.0;-1.0;813.93733275;-1.17;C
Open;Trades;EUR;2026-02-18;SAP;SAP 18SEP26 195 C;Equity and Index Options;8.52;1704.0;-2.0;1849.265620008;-2.34;O
Open;Trades;EUR;2026-08-06;SAP;SAP 18SEP26 195 C;Equity and Index Options;2.2;-440.0;2.0;-477.50990188000003;-2.34;C
Open;Trades;EUR;2026-11-26;SAP;SAP 15JAN27 205 C;Equity and Index Options;4.72;472.0;-1.0;512.237894744;-1.17;O
Open;Trades;EUR;2026-03-10;RMS;RMS 19JUN26 2040 P;Equity and Index Options;180.57;-18057.0;1.0;-19596.355223289;-1.14;C
Open;Trades;EUR;2026-02-18;RMS;RMS 18DEC26 1480 P;Equity and Index Options;30.1;3010.0;-1.0;3266.60182877;-1.14;O
Open;Trades;EUR;2026-04-09;RMS;RMS 18DEC26 1480 P;Equity and Index Options;73.05;-7305.0;1.0;-7927.749620985001;-1.14;C
Open;Trades;EUR;2026-03-10;RMS;RMS 18DEC26 1960 P;Equity and Index Options;198.32;19832.0;-1.0;21522.673577464;-1.14;O
Open;Trades;EUR;2026-03-24;RMS;RMS 18DEC26 1960 P;Equity and Index Options;359.93;-35993.0;1.0;-39061.395223561;-1.14;C
Open;Trades;EUR;2026-03-24;RMS;RMS 17DEC27 1920 P;Equity and Index Options;388.73;38873.0;-1.0;42186.914581321;-1.14;O
Open;Trades;EUR;2026-03-30;RMS;RMS 18DEC26 1520 P;Equity and Index Options;130.095;-6504.75;5.0;-7059.278486940751;-5.7;O
Open;Trades;EUR;2026-11-30;RMS;RMS 18DEC26 1520 P;Equity and Index Options;258.0;5160.0;-2.0;5599.88884932;-2.28;C
Open;Trades;EUR;2026-12-01;RMS;RMS 18DEC26 1520 P;Equity and Index Options;266.775;8003.25;-3.0;8685.52527777525;-3.42;C
Open;Trades;EUR;2026-04-09;RMS;RMS 18DEC26 1600 P;Equity and Index Options;110.55;5527.5;-5.0;5998.7181423675;-5.7;O
Open;Trades;EUR;2026-11-17;RMS;RMS 18DEC26 1600 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;EUR;2026-12-01;RMS;RMS 18DEC26 1600 P;Equity and Index Options;346.775;-10403.25;3.0;-11290.12474257525;-3.42;C
Open;Trades;EUR;2026-09-04;RMS;RMS 18JUN27 1360 P;Equity and Index Options;108.1375;10813.75;-10.0;11735.61977603375;-11.4;O
Open;Trades;EUR;2026-09-04;RMS;RMS 18JUN27 1440 P;Equity and Index Options;146.275;-7313.75;5.0;-7937.2455565337505;-5.7;O
Open;Trades;EUR;2026-03-30;RMS;RMS 17DEC27 1520 P;Equity and Index Options;192.93;-9646.5;5.0;-10468.8619738305;-5.7;O
Open;Trades;EUR;2026-04-09;RMS;RMS 17DEC27 1680 P;Equity and Index Options;215.0;10750.0;-5.0;11666.43510275;-5.7;O
Open;Trades;EUR;2026-09-02;MC;MC 20NOV26 410 P;Equity and Index Options;12.5;2500.0;-2.0;2713.1244425;-2.28;O
Open;Trades;EUR;2026-11-20;MC;MC 20NOV26 410 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;EUR;2026-09-02;MC;MC 20NOV26 430 P;Equity and Index Options;20.2;-2020.0;1.0;-2192.2045495400002;-1.14;O
Open;Trades;EUR;2026-11-20;MC;MC 20NOV26 430 P;Equity and Index Options;0.0;0.0;-1.0;0.0;0.0;"C;Ex"
Open;Trades;EUR;2026-03-17;MC;MC 18DEC26 440 P;Equity and Index Options;37.95;3795.0;-1.0;4118.522903715;-1.14;O
Open;Trades;EUR;2026-11-26;MC;MC 18DEC26 440 P;Equity and Index Options;44.975;-4497.5;1.0;-4880.9108720575005;-1.14;C
Open;Trades;EUR;2026-11-26;MC;MC 18JUN27 415 P;Equity and Index Options;45.975;4597.5;-1.0;4989.4358497575;-1.14;O
Open;Trades;EUR;2026-03-04;RI;RI 20MAR26 93 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;EUR;2026-02-16;SAP;SAP 20MAR26 220 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;EUR;2026-03-10;SAP;SAP 20MAR26 240 P;Equity and Index Options;71.23;-7123.0;1.0;-7730.234161571;-1.17;C
Open;Trades;EUR;2026-03-10;SAP;SAP 18DEC26 190 P;Equity and Index Options;31.79;6358.0;-2.0;6900.018082166001;-2.34;O
Open;Trades;EUR;2026-11-26;SAP;SAP 18DEC26 190 P;Equity and Index Options;4.865;-973.0;2.0;-1055.9480330210001;-2.34;C
Open;Trades;EUR;2026-11-26;SAP;SAP 19MAR27 185 P;Equity and Index Options;11.11;1111.0;-1.0;1205.712502247;-1.17;O
Open;Trades;GBP;2026-10-23;RR.;RR. 15JAN27 11 P;Equity and Index Options;0.465;465.0;-1.0;596.03606814;-1.4;O
Open;Trades;HKD;2026-05-14;16;16 29JUN26 150 C;Equity and Index Options;3.86;15440.0;-4.0;1970.1662490400001;-42.88;O
Open;Trades;HKD;2026-06-29;16;16 29JUN26 150 C;Equity and Index Options;0.0;0.0;4.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-08-03;AMZN;AMZN 18SEP26 300 C;Equity and Index Options;8.03;803.0;-1.0;803.0;-1.0601118;O
Open;Trades;USD;2026-09-18;AMZN;AMZN 18SEP26 300 C;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-11-12;BABA;BABA 18DEC26 90 P;Equity and Index Options;3.45;690.0;-2.0;690.0;-0.880814;O
Open;Trades;USD;2026-12-17;BABA;BABA 18DEC26 90 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2026-11-17;BABA;BABA 15JAN27 90 C;Equity and Index Options;6.0;-600.0;1.0;-600.0;-0.5473;O
Open;Trades;USD;2026-11-17;BABA;BABA 15JAN27 100 C;Equity and Index Options;2.73;273.0;-1.0;273.0;-0.5529238;O
Open;Trades;USD;2026-11-17;BABA;BABA 15JAN27 110 C;Equity and Index Options;1.07;107.0;-1.0;107.0;-0.5495042;O
Open;Trades;USD;2026-11-17;BABA;BABA 15JAN27 75 P;Equity and Index Options;2.39;239.0;-1.0;239.0;-0.5522234;O
Open;Trades;USD;2026-07-22;BHP;BHP 18DEC26 95 C;Equity and Index Options;4.0;1600.0;-4.0;1600.0;0.20468;O
Open;Trades;USD;2026-12-18;BHP;BHP 18DEC26 95 C;Equity and Index Options;0.0;0.0;4.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-02-23;CPRT;CPRT 20MAR26 45 P;Equity and Index Options;0.0;0.0;3.0;0.0;0.0;"A;C"
Open;Trades;USD;2026-04-17;CPRT;CPRT 18JUN26 30 P;Equity and Index Options;0.7;280.0;-4.0;280.0;1.189272;O
Open;Trades;USD;2026-06-18;CPRT;CPRT 18JUN26 30 P;Equity and Index Options;0.0;0.0;4.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-07-22;CPRT;CPRT 18SEP26 32.5 C;Equity and Index Options;0.3;180.0;-6.0;180.0;-9.295248;O
Open;Trades;USD;2026-09-01;CPRT;CPRT 18SEP26 32.5 C;Equity and Index Options;1.121666667;-673.0;6.0;-673.0;-1.04576;"C;P"
Open;Trades;USD;2026-07-22;CPRT;CPRT 18SEP26 25 P;Equity and Index Options;0.65;325.0;-5.0;325.0;-7.749645;O
Open;Trades;USD;2026-09-18;CPRT;CPRT 18SEP26 25 P;Equity and Index Options;0.0;0.0;5.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-09-01;CPRT;CPRT 20NOV26 35 C;Equity and Index Options;1.225;735.0;-6.0;735.0;-1.080641;"O;P"
Open;Trades;USD;2026-11-20;CPRT;CPRT 20NOV26 35 C;Equity and Index Options;0.0;0.0;6.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-07-17;GEHC;GEHC 17JUN27 65 C;Equity and Index Options;8.87;-887.0;1.0;-887.0;-1.04028;O
Open;Trades;USD;2026-07-17;GEHC;GEHC 17JUN27 80 C;Equity and Index Options;3.93;393.0;-1.0;393.0;-1.0516658;O
Open;Trades;USD;2026-07-17;GEHC;GEHC 17JUN27 57.5 P;Equity and Index Options;5.35;535.0;-1.0;535.0;-1.054591;O
Open;Trades;USD;2026-04-01;GLD;GLD 17APR26 425 P;Equity and Index Options;6.42;-642.0;1.0;-642.0;-0.69795;O
Open;Trades;USD;2026-04-17;GLD;GLD 17APR26 425 P;Equity and Index Options;0.0;0.0;-1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-04-01;GLD;GLD 17APR26 430 P;Equity and Index Options;7.94;794.0;-1.0;794.0;-0.70124;O
Open;Trades;USD;2026-04-17;GLD;GLD 17APR26 430 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-11-25;GLD;GLD 15JAN27 315 P;Equity and Index Options;15.22;-1522.0;1.0;-1522.0;-1.04028;O
Open;Trades;USD;2026-09-04;GLD;GLD 15JAN27 390 P;Equity and Index Options;13.75;2750.0;-2.0;2750.0;-0.45783;O
Open;Trades;USD;2026-11-24;GLD;GLD 15JAN27 390 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2026-09-04;GLD;GLD 15JAN27 405 P;Equity and Index Options;20.5;-2050.0;1.0;-2050.0;-0.5473;O
Open;Trades;USD;2026-11-25;GLD;GLD 15JAN27 405 P;Equity and Index Options;90.65;9065.0;-1.0;9065.0;-1.227019;C
Open;Trades;USD;2026-03-10;GOOG;GOOG 17APR26 330 C;Equity and Index Options;4.3;860.0;-2.0;860.0;-1.40248;O
Open;Trades;USD;2026-04-14;GOOG;GOOG 17APR26 330 C;Equity and Index Options;3.62;-724.0;2.0;-724.0;-1.4009;"C;P"
Open;Trades;USD;2026-04-14;GOOG;GOOG 22MAY26 350 C;Equity and Index Options;7.88;1576.0;-2.0;1576.0;-1.4399456;"O;P"
Open;Trades;USD;2026-05-04;GOOG;GOOG 22MAY26 350 C;Equity and Index Options;32.43;-6486.0;2.0;-6486.0;-0.6965;C
Open;Trades;USD;2026-05-04;GOOG;GOOG 18DEC26 410 C;Equity and Index Options;32.06;6412.0;-2.0;6412.0;-0.8351672;O
Open;Trades;USD;2026-12-18;GOOG;GOOG 18DEC26 410 C;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-08-10;GOOG;GOOG 21JAN28 250 C;Equity and Index Options;132.315;-26463.0;2.0;-26463.0;-1.3666;"O;P"
Open;Trades;USD;2026-08-10;GOOG;GOOG 21JAN28 250 P;Equity and Index Options;13.475;2695.0;-2.0;2695.0;-1.428697;"O;P"
Open;Trades;USD;2026-03-06;ICE;ICE 17APR26 180 C;Equity and Index Options;1.26;378.0;-3.0;378.0;-2.10372;"O;P"
Open;Trades;USD;2026-04-17;ICE;ICE 17APR26 180 C;Equity and Index Options;0.0;0.0;3.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-09-04;LULU;LULU 15JAN27 85 P;Equity and Index Options;4.6;920.0;-2.0;920.0;-0.892132;O
Open;Trades;USD;2026-03-06;META;META 17APR26 695 C;Equity and Index Options;10.45;1045.0;-1.0;1045.0;-0.70124;O
Open;Trades;USD;2026-04-17;META;META 17APR26 695 C;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-03-06;META;META 17APR26 580 P;Equity and Index Options;9.78;-978.0;1.0;-978.0;-0.69795;O
Open;Trades;USD;2026-04-01;META;META 17APR26 580 P;Equity and Index Options;18.4;1840.0;-1.0;1840.0;-0.77124;C
Open;Trades;USD;2026-03-30;META;META 15JAN27 570 C;Equity and Index Options;69.05;6905.0;-1.0;6905.0;-1.05124;O
Open;Trades;USD;2026-04-01;META;META 15JAN27 570 C;Equity and Index Options;97.35;-9735.0;1.0;-9735.0;-1.04795;C
Open;Trades;USD;2026-04-01;META;META 15JAN27 640 C;Equity and Index Options;65.4;6540.0;-1.0;6540.0;-1.05124;O
Open;Trades;USD;2026-04-10;META;META 15JAN27 640 C;Equity and Index Options;89.8;-8980.0;1.0;-8980.0;-0.69795;C
Open;Trades;USD;2026-04-10;META;META 15JAN27 800 C;Equity and Index Options;35.54;7108.0;-2.0;7108.0;-0.8489048;O
Open;Trades;USD;2026-04-10;META;META 15JAN27 460 P;Equity and Index Options;19.72;1972.0;-1.0;1972.0;-0.7418632;O
Open;Trades;USD;2026-03-30;META;META 15JAN27 520 P;Equity and Index Options;62.73;-6273.0;1.0;-6273.0;-1.04795;O
Open;Trades;USD;2026-02-27;META;META 15JAN27 640 P;Equity and Index Options;77.25;7725.0;-1.0;7725.0;-0.80204;O
Open;Trades;USD;2026-01-02;MSFT;MSFT 18JUN26 430 P;Equity and Index Options;15.55;1555.0;-1.0;1555.0;-1.05204;O
Open;Trades;USD;2026-04-02;MSFT;MSFT 18JUN26 430 P;Equity and Index Options;61.03;-6103.0;1.0;-6103.0;-1.05045;C
Open;Trades;USD;2026-01-29;MSFT;MSFT 15JAN27 420 P;Equity and Index Options;40.65;4065.0;-1.0;4065.0;-1.05454;O
Open;Trades;USD;2026-04-02;MSFT;MSFT 15JAN27 420 P;Equity and Index Options;65.66;6566.0;-1.0;6566.0;-1.1889996;O
Open;Trades;USD;2026-11-13;MU;MU 15JAN27 760 C;Equity and Index Options;86.75;-8675.0;1.0;-8675.0;-0.5473;O
Open;Trades;USD;2026-11-13;MU;MU 15JAN27 800 C;Equity and Index Options;68.95;6895.0;-1.0;6895.0;-0.689337;O
Open;Trades;USD;2026-11-13;MU;MU 15JAN27 700 P;Equity and Index Options;55.3;5530.0;-1.0;5530.0;-0.661218;O
Open;Trades;USD;2026-08-07;NBIS;NBIS 18DEC26 140 P;Equity and Index Options;24.14;4828.0;-2.0;4828.0;-0.7849768;O
Open;Trades;USD;2026-11-30;NBIS;NBIS 18DEC26 140 P;Equity and Index Options;43.87;-8774.0;2.0;-8774.0;-0.67894;"C;P"
Open;Trades;USD;2026-08-07;NBIS;NBIS 18DEC26 170 P;Equity and Index Options;39.78;-3978.0;1.0;-3978.0;-0.68947;O
Open;Trades;USD;2026-08-14;NBIS;NBIS 18DEC26 170 P;Equity and Index Options;15.94;3188.0;-2.0;3188.0;-0.7511928;"C;O"
Open;Trades;USD;2026-10-16;NBIS;NBIS 18DEC26 170 P;Equity and Index Options;24.4;-2440.0;1.0;-2440.0;-0.5473;C
Open;Trades;USD;2026-08-14;NBIS;NBIS 18DEC26 190 P;Equity and Index Options;22.38;-2238.0;1.0;-2238.0;-0.68947;O
Open;Trades;USD;2026-10-16;NBIS;NBIS 18DEC26 190 P;Equity and Index Options;36.9;3690.0;-1.0;3690.0;-0.623314;C
Open;Trades;USD;2026-11-30;NBIS;NBIS 17JUN27 120 P;Equity and Index Options;43.87;8774.0;-2.0;8774.0;-0.8596844;"O;P"
Open;Trades;USD;2026-11-13;NVDA;NVDA 15JAN27 165 C;Equity and Index Options;12.43;-1243.0;1.0;-1243.0;-0.5473;O
Open;Trades;USD;2026-11-13;NVDA;NVDA 15JAN27 185 C;Equity and Index Options;5.85;585.0;-1.0;585.0;-0.559351;O
Open;Trades;USD;2026-11-13;NVDA;NVDA 15JAN27 145 P;Equity and Index Options;7.6;760.0;-1.0;760.0;-0.562956;O
Open;Trades;USD;2026-02-18;NVO;NVO 20MAR26 60 C;Equity and Index Options;0.29;58.0;-2.0;58.0;-1.40408;O
Open;Trades;USD;2026-03-20;NVO;NVO 20MAR26 60 C;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-02-23;NVO;NVO 20MAR26 65 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2026-02-18;PDD;PDD 20MAR26 100 P;Equity and Index Options;3.25;325.0;-1.0;325.0;-1.05204;O
Open;Trades;USD;2026-03-20;PDD;PDD 20MAR26 100 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2026-05-12;PDD;PDD 20NOV26 100 C;Equity and Index Options;10.75;-1075.0;1.0;-1075.0;-0.69825;O
Open;Trades;USD;2026-11-20;PDD;PDD 20NOV26 100 C;Equity and Index Options;0.0;0.0;-1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-05-12;PDD;PDD 20NOV26 130 C;Equity and Index Options;3.13;313.0;-1.0;313.0;-0.7079878;O
Open;Trades;USD;2026-11-20;PDD;PDD 20NOV26 130 C;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-05-12;PDD;PDD 18DEC26 100 C;Equity and Index Options;12.32;-1232.0;1.0;-1232.0;-1.05075;O
Open;Trades;USD;2026-05-12;PDD;PDD 18DEC26 100 C;Equity and Index Options;12.01;-1201.0;1.0;-1201.0;-0.69825;O
Open;Trades;USD;2026-11-19;PDD;PDD 18DEC26 100 C;Equity and Index Options;0.31;62.0;-2.0;62.0;-0.8318772;C
Open;Trades;USD;2026-03-19;PDD;PDD 18DEC26 110 C;Equity and Index Options;11.57;-1157.0;1.0;-1157.0;-1.05045;O
Open;Trades;USD;2026-11-19;PDD;PDD 18DEC26 110 C;Equity and Index Options;0.06;6.0;-1.0;6.0;-0.7654236;C
Open;Trades;USD;2026-05-12;PDD;PDD 18DEC26 120 C;Equity and Index Options;5.94;594.0;-1.0;594.0;-1.0662764;O
Open;Trades;USD;2026-05-12;PDD;PDD 18DEC26 120 C;Equity and Index Options;5.73;573.0;-1.0;573.0;-0.7133438;O
Open;Trades;USD;2026-12-18;PDD;PDD 18DEC26 120 C;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-03-19;PDD;PDD 18DEC26 130 C;Equity and Index Options;6.41;641.0;-1.0;641.0;-1.05374;O
Open;Trades;USD;2026-11-19;PDD;PDD 18DEC26 130 C;Equity and Index Options;0.02;-2.0;1.0;-2.0;-0.7833;C
Open;Trades;USD;2026-03-19;PDD;PDD 18DEC26 90 P;Equity and Index Options;9.77;977.0;-1.0;977.0;-1.05374;O
Open;Trades;USD;2026-05-12;PDD;PDD 18DEC26 90 P;Equity and Index Options;8.08;808.0;-1.0;808.0;-1.0706848;O
Open;Trades;USD;2026-05-12;PDD;PDD 18DEC26 90 P;Equity and Index Options;8.12;812.0;-1.0;812.0;-0.7182672;O
Open;Trades;USD;2026-05-12;PDD;PDD 18DEC26 90 P;Equity and Index Options;8.28;828.0;-1.0;828.0;-0.7185968;O
Open;Trades;USD;2026-12-17;PDD;PDD 18DEC26 90 P;Equity and Index Options;0.0;0.0;4.0;0.0;0.0;"A;C"
Open;Trades;USD;2026-08-07;SKHY;SKHY 18DEC26 115 P;Equity and Index Options;16.44;3288.0;-2.0;3288.0;0.1655672;O
Open;Trades;USD;2026-12-18;SKHY;SKHY 18DEC26 115 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-08-07;SKHY;SKHY 18DEC26 130 P;Equity and Index Options;24.43;-2443.0;1.0;-2443.0;-0.23006;O
Open;Trades;USD;2026-12-18;SKHY;SKHY 18DEC26 130 P;Equity and Index Options;2.85;285.0;-1.0;285.0;-1.017171;C
Open;Trades;USD;2026-11-13;SKHY;SKHY 15JAN27 125 P;Equity and Index Options;11.4;1140.0;-1.0;1140.0;-0.806784;O
Open;Trades;USD;2026-03-20;TSM;TSM 20MAR26 230 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-11-17;TSM;TSM 19MAR27 360 C;Equity and Index Options;38.05;-3805.0;1.0;-3805.0;-0.5473;O
Open;Trades;USD;2026-11-17;TSM;TSM 19MAR27 400 C;Equity and Index Options;21.2;2120.0;-1.0;2120.0;-0.590972;O
Open;Trades;USD;2026-11-17;TSM;TSM 19MAR27 310 P;Equity and Index Options;17.85;1785.0;-1.0;1785.0;-0.584071;O
Open;Trades;USD;2026-01-29;UNH;UNH 20FEB26 350 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2026-02-18;UNH;UNH 20MAR26 320 C;Equity and Index Options;1.67;334.0;-2.0;334.0;-0.90408;O
Open;Trades;USD;2026-03-20;UNH;UNH 20MAR26 320 C;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-04-02;UNH;UNH 15MAY26 280 C;Equity and Index Options;16.08;-1608.0;1.0;-1608.0;-1.05045;O
Open;Trades;USD;2026-05-14;UNH;UNH 15MAY26 280 C;Equity and Index Options;118.9;11890.0;-1.0;11890.0;-0.946474;C
Open;Trades;USD;2026-04-02;UNH;UNH 15MAY26 300 C;Equity and Index Options;8.25;1650.0;-2.0;1650.0;-1.44147;O
Open;Trades;USD;2026-04-07;UNH;UNH 15MAY26 300 C;Equity and Index Options;18.745;-3749.0;2.0;-3749.0;-0.6959;"C;P"
Open;Trades;USD;2026-04-07;UNH;UNH 18SEP26 330 C;Equity and Index Options;19.745;3949.0;-2.0;3949.0;-0.7838294;"O;P"
Open;Trades;USD;2026-05-04;UNH;UNH 18SEP26 330 C;Equity and Index Options;52.78;-10556.0;2.0;-10556.0;-0.6965;C
Open;Trades;USD;2026-05-14;UNH;UNH 18DEC26 440 C;Equity and Index Options;26.02;2602.0;-1.0;2602.0;-0.7551412;O
Open;Trades;USD;2026-12-18;UNH;UNH 18DEC26 440 C;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2026-07-22;UNH;UNH 15JAN27 360 P;Equity and Index Options;12.2;1220.0;-1.0;1220.0;-1.061722;O
Open;Trades;USD;2026-07-22;UNH;UNH 17JUN27 360 P;Equity and Index Options;21.5;2150.0;-1.0;2150.0;-1.08088;O
Open;Trades;USD;2026-05-04;UNH;UNH 17DEC27 390 C;Equity and Index Options;54.1;5410.0;-1.0;5410.0;-0.812986;O
Open;Trades;USD;2026-05-14;UNH;UNH 17DEC27 390 C;Equity and Index Options;75.35;-7535.0;1.0;-7535.0;-0.69825;C
Open;Trades;USD;2026-05-04;UNH;UNH 17DEC27 400 C;Equity and Index Options;50.46;5046.0;-1.0;5046.0;-0.8054876;O
Open;Trades;USD;2026-05-14;UNH;UNH 17DEC27 400 C;Equity and Index Options;71.17;-7117.0;1.0;-7117.0;-0.69825;C
Open;Trades;USD;2026-06-12;912797UE5;912797UE5 3.8394375%;Treasury Bills;96.9013111;-96901.31;100000.0;-96901.31;-5.0;O
Open;Trades;USD;2026-06-12;912797UX3;912797UX3 3.815%;Treasury Bills;96.61841;-104347.88;108000.0;-104347.88;-7.5;O
Open;Trades;USD;2026-06-22;912797VF1;912797VF1 4.043%;Treasury Bills;96.212;-31749.96;33000.0;-31749.96;-12.5;"O;P"
Open;Trades;USD;2026-06-23;912797VF1;912797VF1 4.03054553%;Treasury Bills;96.268675;-84716.43;88000.0;-84716.43;-5.0;O
Open;Trades;USD;2026-07-10;912797VF1;912797VF1 3.986%;Treasury Bills;96.470857091;-137953.32;143000.0;-137953.32;-7.5;"O;P"
Open;Trades;USD;2026-08-06;912797VQ7;912797VQ7 4.05724169%;Treasury Bills;96.4099167;-96409.92;100000.0;-96409.92;-5.0;O
Open;Trades;USD;2026-08-06;912797VQ7;912797VQ7 4.011%;Treasury Bills;96.41821;-79062.93;82000.0;-79062.93;-7.5;O
Open;Trades;USD;2026-08-31;912797VR5;912797VR5 4.1558258%;Treasury Bills;96.2942056;-96294.21;100000.0;-96294.21;-5.0;O
Open;Corporate Actions;EUR;2026-11-25;RI;RI;Stocks;;0.0;100.0;0.0;;
Open;Transaction Fees;EUR;2026-03-04;RI;RI;Stocks;93.0;-37.2;0.0;-40.3712917044;;
Open;Transaction Fees;EUR;2026-11-17;RMS;RMS;Stocks;1600.0;-128.0;0.0;-138.911971456;;
Open;Transaction Fees;EUR;2026-11-20;MC;MC;Stocks;410.0;-164.0;0.0;-177.980963428;;
Open;Transaction Fees;HKD;2026-04-01;1810;1810;Stocks;31.8;-7.18126;0.0;-0.9163391241956601;;
Open;Transaction Fees;HKD;2026-04-10;1810;1810;Stocks;31.0;-7.1767;0.0;-0.9157572616247001;;
Open;Transaction Fees;HKD;2026-04-10;700;700;Stocks;502.0;-52.4307;0.0;-6.690232872638701;;
Open;Withholding Tax;EUR;2026-02-18;RMS;RMS;;;-3.72;;-4.03712917044;;
Open;Withholding Tax;EUR;2026-04-23;RMS;RMS;;;-9.68;;-10.50521784136;;
Open;Withholding Tax;EUR;2026-04-23;RMS;RMS;;;9.68;;10.50521784136;;
Open;Withholding Tax;EUR;2026-04-23;RMS;RMS;;;-9.68;;-10.50521784136;;
Open;Withholding Tax;EUR;2026-04-30;MC;MC;;;-18.75;;-20.34843331875;;
Open;Withholding Tax;EUR;2026-05-08;SAP;SAP;;;-61.32;;-66.54751632564;;
Open;Withholding Tax;EUR;2026-07-24;RI;RI;;;-58.75;;-63.75842439875;;
Open;Withholding Tax;EUR;2026-12-03;MC;MC;;;-151.25;;-164.14402877125;;
Open;Withholding Tax;HKD;2026-01-26;1398;1398;;;-90.57;;-11.55686251137;;
Open;Withholding Tax;HKD;2026-01-26;1398;1398;;;90.57;;11.55686251137;;
Open;Withholding Tax;HKD;2026-01-26;1398;1398;;;-90.57;;-11.55686251137;;
Open;Withholding Tax;HKD;2026-01-26;939;939;;;-81.86;;-10.44545396026;;
Open;Withholding Tax;HKD;2026-02-09;3968;3968;;;-33.22;;-4.23891987002;;
Open;Withholding Tax;HKD;2026-06-16;1398;1398;;;-116.65;;-14.884708092650001;;
Open;Withholding Tax;HKD;2026-06-26;386;386;;;-25.78;;-3.2895651489800004;;
Open;Withholding Tax;HKD;2026-07-15;2318;2318;;;-100.56;;-12.831600906960002;;
Open;Withholding Tax;HKD;2026-07-31;857;857;;;-22.27;;-2.8416840910700003;;
Open;Withholding Tax;HKD;2026-08-13;390;390;;;-98.9;;-12.619782514900002;;
Open;Withholding Tax;HKD;2026-08-21;3968;3968;;;-57.66;;-7.35749908806;;
Open;Withholding Tax;HKD;2026-08-21;939;939;;;-93.42;;-11.92052661822;;
Open;Withholding Tax;HKD;2026-10-14;386;386;;;-24.46;;-3.1211312468600005;;
Open;Withholding Tax;HKD;2026-10-14;390;390;;;-0.35;;-0.04466050435;;
Open;Withholding Tax;HKD;2026-10-16;2318;2318;;;-56.67;;-7.231173661470001;;
Open;Withholding Tax;HKD;2026-10-26;857;857;;;-36.57;;-4.666384697370001;;
Open;Withholding Tax;HKD;2026-11-25;1398;1398;;;-103.54;;-13.211853201140002;;
Open;Withholding Tax;USD;2025-03-21;IVV;IVV;;;-0.01;;-0.01;;
Open;Withholding Tax;USD;2025-03-21;IVV;IVV;;;-0.25;;-0.25;;
Open;Withholding Tax;USD;2025-03-21;IVV;IVV;;;51.84;;51.84;;
Open;Withholding Tax;USD;2025-03-21;IVV;IVV;;;-51.59;;-51.59;;
Open;Withholding Tax;USD;2025-06-20;IVV;IVV;;;-0.27;;-0.27;;
Open;Withholding Tax;USD;2025-06-20;IVV;IVV;;;56.01;;56.01;;
Open;Withholding Tax;USD;2025-06-20;IVV;IVV;;;-55.74;;-55.74;;
Open;Withholding Tax;USD;2025-09-19;IVV;IVV;;;59.84;;59.84;;
Open;Withholding Tax;USD;2025-09-19;IVV;IVV;;;-59.55;;-59.55;;
Open;Withholding Tax;USD;2025-12-19;IVV;IVV;;;72.41;;72.41;;
Open;Withholding Tax;USD;2025-12-19;IVV;IVV;;;-72.05;;-72.05;;
Open;Withholding Tax;USD;2026-01-08;TSM;TSM;;;-116.92;;-116.92;;
Open;Withholding Tax;USD;2026-02-02;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2026-02-26;FAST;FAST;;;-7.2;;-7.2;;
Open;Withholding Tax;USD;2026-03-16;GOOG;GOOG;;;-25.2;;-25.2;;
Open;Withholding Tax;USD;2026-03-17;UNH;UNH;;;-132.6;;-132.6;;
Open;Withholding Tax;USD;2026-03-20;IVV;IVV;;;-53.51;;-53.51;;
Open;Withholding Tax;USD;2026-03-26;META;META;;;-31.5;;-31.5;;
Open;Withholding Tax;USD;2026-03-27;NOV;NOV;;;-8.1;;-8.1;;
Open;Withholding Tax;USD;2026-03-31;ICE;ICE;;;-18.56;;-18.56;;
Open;Withholding Tax;USD;2026-03-31;ICE;ICE;;;-28.24;;-28.24;;
Open;Withholding Tax;USD;2026-04-08;NVO;NVO;;;-65.74;;-65.74;;
Open;Withholding Tax;USD;2026-04-09;TSM;TSM;;;-59.16;;-59.16;;
Open;Withholding Tax;USD;2026-05-01;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2026-05-26;FAST;FAST;;;-7.13;;-7.13;;
Open;Withholding Tax;USD;2026-05-26;FAST;FAST;;;-0.07;;-0.07;;
Open;Withholding Tax;USD;2026-06-12;NOV;NOV;;;-0.46;;-0.46;;
Open;Withholding Tax;USD;2026-06-12;NOV;NOV;;;-7.64;;-7.64;;
Open;Withholding Tax;USD;2026-06-15;GOOG;GOOG;;;-26.4;;-26.4;;
Open;Withholding Tax;USD;2026-06-18;IVV;IVV;;;-59.87;;-59.87;;
Open;Withholding Tax;USD;2026-06-23;UNH;UNH;;;-139.2;;-139.2;;
Open;Withholding Tax;USD;2026-06-25;META;META;;;-31.5;;-31.5;;
Open;Withholding Tax;USD;2026-06-26;NOV;NOV;;;-8.1;;-8.1;;
Open;Withholding Tax;USD;2026-06-30;ICE;ICE;;;-1.4;;-1.4;;
Open;Withholding Tax;USD;2026-06-30;ICE;ICE;;;-45.4;;-45.4;;
Open;Withholding Tax;USD;2026-07-09;TSM;TSM;;;-59.18;;-59.18;;
Open;Withholding Tax;USD;2026-08-03;FCX;FCX;;;-2.03;;-2.03;;
Open;Withholding Tax;USD;2026-08-03;FCX;FCX;;;-20.48;;-20.48;;
Open;Withholding Tax;USD;2026-08-25;FAST;FAST;;;-7.8;;-7.8;;
Open;Withholding Tax;USD;2026-08-25;NVO;NVO;;;-31.28;;-31.28;;
Open;Withholding Tax;USD;2026-09-14;GOOG;GOOG;;;-13.2;;-13.2;;
Open;Withholding Tax;USD;2026-09-18;IVV;IVV;;;-66.08;;-66.08;;
Open;Withholding Tax;USD;2026-09-22;UNH;UNH;;;-139.2;;-139.2;;
Open;Withholding Tax;USD;2026-09-25;NOV;NOV;;;-8.1;;-8.1;;
Open;Withholding Tax;USD;2026-09-28;META;META;;;-31.5;;-31.5;;
Open;Withholding Tax;USD;2026-09-30;ICE;ICE;;;-46.8;;-46.8;;
Open;Withholding Tax;USD;2026-10-08;TSM;TSM;;;-69.07;;-69.07;;
Open;Withholding Tax;USD;2026-11-02;FCX;FCX;;;-21.06;;-21.06;;
Open;Withholding Tax;USD;2026-11-02;FCX;FCX;;;-1.44;;-1.44;;
Open;Withholding Tax;USD;2026-11-25;FAST;FAST;;;-6.86;;-6.86;;
Open;Withholding Tax;USD;2026-11-25;FAST;FAST;;;-0.94;;-0.94;;
Open;Withholding Tax;USD;2026-12-14;GOOG;GOOG;;;-13.2;;-13.2;;
Open;Withholding Tax;USD;2026-12-15;UNH;UNH;;;-139.2;;-139.2;;
Open;Withholding Tax;USD;2026-12-18;IVV;IVV;;;-82.77;;-82.77;;
Open;Withholding Tax;USD;2026-12-18;NOV;NOV;;;-8.1;;-8.1;;
Open;Dividends;CNH;2026-07-31;3188;3188;;;548.9;;81.76066177839999;;
Open;Dividends;CNH;2026-07-31;3188;3188;;;1.1;;0.1638490216;;
Open;Dividends;EUR;2026-02-18;RMS;RMS;;;15.0;;16.278746655;;
Open;Dividends;EUR;2026-04-23;RMS;RMS;;;39.0;;42.324741303;;
Open;Dividends;EUR;2026-04-30;MC;MC;;;75.0;;81.393733275;;
Open;Dividends;EUR;2026-05-08;SAP;SAP;;;232.5;;252.3205731525;;
Open;Dividends;EUR;2026-05-08;SAP;SAP;;;17.5;;18.9918710975;;
Open;Dividends;EUR;2026-07-24;RI;RI;;;235.0;;255.033697595;;
Open;Dividends;EUR;2026-12-03;MC;MC;;;605.0;;656.576115085;;
Open;Dividends;GBP;2026-06-03;RR.;RR.;;;5.0;;6.40898998;;
Open;Dividends;GBP;2026-09-23;RR.;RR.;;;6.0;;7.690787976000001;;
Open;Dividends;HKD;2026-01-26;1398;1398;;;931.62;;118.87605446442001;;
Open;Dividends;HKD;2026-01-26;939;939;;;818.62;;104.45709163142001;;
Open;Dividends;HKD;2026-02-09;3968;3968;;;220.7;;28.1616380287;;
Open;Dividends;HKD;2026-02-09;3968;3968;;;333.34;;42.53466434294;;
Open;Dividends;HKD;2026-03-19;16;16;;;4410.0;;562.7223548100001;;
Open;Dividends;HKD;2026-03-27;14;14;;;810.0;;103.35716721000001;;
Open;Dividends;HKD;2026-04-23;808;808;;;1142.0;;145.720845622;;
Open;Dividends;HKD;2026-04-30;5;5;;;8148.56;;1039.7679980749601;;
Open;Dividends;HKD;2026-04-30;5;5;;;306.5;;39.1098416665;;
Open;Dividends;HKD;2026-05-07;1972;1972;;;4480.0;;571.6544556800001;;
Open;Dividends;HKD;2026-05-14;2888;2888;;;3.84;;0.48998953344;;
Open;Dividends;HKD;2026-05-14;2888;2888;;;103.61;;13.22078530201;;
Open;Dividends;HKD;2026-05-29;215;215;;;2605.0;;332.401753805;;
Open;Dividends;HKD;2026-05-29;2800;2800;;;285.0;;36.366410685000005;;
Open;Dividends;HKD;2026-06-01;700;700;;;3741.8;;477.45907193380003;;
Open;Dividends;HKD;2026-06-12;1299;1299;;;864.48;;110.30889371568001;;
Open;Dividends;HKD;2026-06-12;27;27;;;800.0;;102.08115280000001;;
Open;Dividends;HKD;2026-06-16;1398;1398;;;1166.46;;148.84197686886003;;
Open;Dividends;HKD;2026-06-22;66;66;;;439.66;;56.10124955006001;;
Open;Dividends;HKD;2026-06-22;66;66;;;5.34;;0.6813916949400001;;
Open;Dividends;HKD;2026-06-25;1883;1883;;;1300.0;;165.88187330000002;;
Open;Dividends;HKD;2026-06-26;386;386;;;257.8;;32.8956514898;;
Open;Dividends;HKD;2026-06-26;5;5;;;1661.92;;212.06338682672003;;
Open;Dividends;HKD;2026-06-26;5;5;;;217.73;;27.78266174893;;
Open;Dividends;HKD;2026-06-30;2828;2828;;;280.0;;35.728403480000004;;
Open;Dividends;HKD;2026-07-15;2318;2318;;;1005.64;;128.32111312724;;
Open;Dividends;HKD;2026-07-31;857;857;;;222.66;;28.411736853060003;;
Open;Dividends;HKD;2026-07-31;857;857;;;316.75;;40.417756436750004;;
Open;Dividends;HKD;2026-08-07;3918;3918;;;172.04;;21.95255190964;;
Open;Dividends;HKD;2026-08-13;390;390;;;989.0;;126.19782514900001;;
Open;Dividends;HKD;2026-08-21;3968;3968;;;576.63;;73.57881892383;;
Open;Dividends;HKD;2026-08-21;939;939;;;936.74;;119.52937384234001;;
Open;Dividends;HKD;2026-09-11;14;14;;;270.0;;34.45238907;;
Open;Dividends;HKD;2026-09-15;27;27;;;900.0;;114.8412969;;
Open;Dividends;HKD;2026-09-15;66;66;;;0.84;;0.10718521044;;
Open;Dividends;HKD;2026-09-15;66;66;;;209.16;;26.68911739956;;
Open;Dividends;HKD;2026-09-16;215;215;;;1140.0;;145.46564274000002;;
Open;Dividends;HKD;2026-09-18;808;808;;;1126.0;;143.67922256600002;;
Open;Dividends;HKD;2026-09-22;1299;1299;;;323.4;;41.2663060194;;
Open;Dividends;HKD;2026-09-25;5;5;;;1881.81;;240.12166768821;;
Open;Dividends;HKD;2026-09-28;3918;3918;;;154.74;;19.745046980340003;;
Open;Dividends;HKD;2026-09-29;2888;2888;;;31.98;;4.08069408318;;
Open;Dividends;HKD;2026-09-29;2888;2888;;;12.79;;1.63202243039;;
Open;Dividends;HKD;2026-09-30;1883;1883;;;500.0;;63.800720500000004;;
Open;Dividends;HKD;2026-09-30;2828;2828;;;260.0;;33.17637466;;
Open;Dividends;HKD;2026-10-08;1972;1972;;;2072.0;;264.39018575200004;;
Open;Dividends;HKD;2026-10-14;386;386;;;244.6;;31.211312468600003;;
Open;Dividends;HKD;2026-10-14;390;390;;;3.6;;0.45936518760000006;;
Open;Dividends;HKD;2026-10-14;390;390;;;659.69;;84.17739461329002;;
Open;Dividends;HKD;2026-10-16;2318;2318;;;566.73;;72.31556465793001;;
Open;Dividends;HKD;2026-10-26;857;857;;;207.41;;26.46581487781;;
Open;Dividends;HKD;2026-10-26;857;857;;;370.0;;47.21253317;;
Open;Dividends;HKD;2026-11-19;16;16;;;13185.0;;1682.424999585;;
Open;Dividends;HKD;2026-11-25;1398;1398;;;1061.13;;135.40171708833003;;
Open;Dividends;HKD;2026-11-30;2800;2800;;;855.0;;109.099232055;;
Open;Dividends;HKD;2026-12-17;5;5;;;1879.67;;239.84860060447002;;
Open;Dividends;SGD;2026-02-27;HMN;HMN;;;0.96;;0.7374294835199999;;
Open;Dividends;SGD;2026-02-27;HMN;HMN;;;0.26;;0.19972048512;;
Open;Dividends;SGD;2026-02-27;HMN;HMN;;;0.36;;0.27653605632;;
Open;Dividends;SGD;2026-02-27;HMN;HMN;;;0.86;;0.66061391232;;
Open;Dividends;SGD;2026-03-24;C38U;C38U;;;0.8;;0.6145245696;;
Open;Dividends;SGD;2026-03-24;C38U;C38U;;;0.4;;0.3072622848;;
Open;Dividends;SGD;2026-03-24;C38U;C38U;;;9.04;;6.944127636479999;;
Open;Dividends;SGD;2026-04-17;D05;D05;;;33.0;;25.349138496;;
Open;Dividends;SGD;2026-04-17;D05;D05;;;145.2;;111.53620938239999;;
Open;Dividends;SGD;2026-05-08;O39;O39;;;128.0;;98.323931136;;
Open;Dividends;SGD;2026-05-08;O39;O39;;;336.0;;258.100319232;;
Open;Dividends;SGD;2026-05-14;9CI;9CI;;;144.0;;110.614422528;;
Open;Dividends;SGD;2026-05-14;BS6;BS6;;;1400.0;;1075.4179968;;
Open;Dividends;SGD;2026-05-14;F34;F34;;;900.0;;691.3401408;;
Open;Dividends;SGD;2026-05-20;D05;D05;;;33.0;;25.349138496;;
Open;Dividends;SGD;2026-05-20;D05;D05;;;145.2;;111.53620938239999;;
Open;Dividends;SGD;2026-06-08;C38U;C38U;;;0.6;;0.4608934272;;
Open;Dividends;SGD;2026-06-08;C38U;C38U;;;0.13;;0.09986024256;;
Open;Dividends;SGD;2026-06-08;C38U;C38U;;;8.1;;6.2220612672;;
Open;Dividends;SGD;2026-08-25;D05;D05;;;145.2;;111.53620938239999;;
Open;Dividends;SGD;2026-08-25;D05;D05;;;33.0;;25.349138496;;
Open;Dividends;SGD;2026-08-28;HMN;HMN;;;0.26;;0.19972048512;;
Open;Dividends;SGD;2026-08-28;HMN;HMN;;;1.22;;0.93714996864;;
Open;Dividends;SGD;2026-08-28;HMN;HMN;;;0.24;;0.18435737087999998;;
Open;Dividends;SGD;2026-08-28;O39;O39;;;376.0;;288.826547712;;
Open;Dividends;SGD;2026-09-02;F34;F34;;;450.0;;345.6700704;;
Open;Dividends;SGD;2026-09-25;C38U;C38U;;;0.42;;0.32262539904;;
Open;Dividends;SGD;2026-09-25;C38U;C38U;;;4.0;;3.072622848;;
Open;Dividends;SGD;2026-09-25;C38U;C38U;;;0.11;;0.08449712832;;
Open;Dividends;SGD;2026-11-24;D05;D05;;;33.0;;25.349138496;;
Open;Dividends;SGD;2026-11-24;D05;D05;;;145.2;;111.53620938239999;;
Open;Dividends;USD;2026-01-08;TSM;TSM;;;556.79;;556.79;;
Open;Dividends;USD;2026-02-02;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2026-02-26;FAST;FAST;;;24.0;;24.0;;
Open;Dividends;USD;2026-03-16;GOOG;GOOG;;;84.0;;84.0;;
Open;Dividends;USD;2026-03-17;UNH;UNH;;;442.0;;442.0;;
Open;Dividends;USD;2026-03-20;IVV;IVV;;;178.35;;178.35;;
Open;Dividends;USD;2026-03-26;BHP;BHP;;;1736.37;;1736.37;;
Open;Dividends;USD;2026-03-26;META;META;;;105.0;;105.0;;
Open;Dividends;USD;2026-03-27;NOV;NOV;;;27.0;;27.0;;
Open;Dividends;USD;2026-03-31;ICE;ICE;;;61.88;;61.88;;
Open;Dividends;USD;2026-03-31;ICE;ICE;;;94.12;;94.12;;
Open;Dividends;USD;2026-04-02;SOUHY;SOUHY;;;53.82;;53.82;;
Open;Dividends;USD;2026-04-08;NVO;NVO;;;243.48;;243.48;;
Open;Dividends;USD;2026-04-09;TSM;TSM;;;281.7;;281.7;;
Open;Dividends;USD;2026-04-23;9618;9618;;;9.5;;9.5;;
Open;Dividends;USD;2026-05-01;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2026-05-13;H78;H78;;;190.0;;190.0;;
Open;Dividends;USD;2026-05-26;FAST;FAST;;;23.76;;23.76;;
Open;Dividends;USD;2026-05-26;FAST;FAST;;;0.24;;0.24;;
Open;Dividends;USD;2026-06-12;NOV;NOV;;;1.53;;1.53;;
Open;Dividends;USD;2026-06-12;NOV;NOV;;;25.47;;25.47;;
Open;Dividends;USD;2026-06-15;GOOG;GOOG;;;88.0;;88.0;;
Open;Dividends;USD;2026-06-18;IVV;IVV;;;199.57;;199.57;;
Open;Dividends;USD;2026-06-23;UNH;UNH;;;464.0;;464.0;;
Open;Dividends;USD;2026-06-25;META;META;;;105.0;;105.0;;
Open;Dividends;USD;2026-06-26;NOV;NOV;;;27.0;;27.0;;
Open;Dividends;USD;2026-06-30;ICE;ICE;;;4.68;;4.68;;
Open;Dividends;USD;2026-06-30;ICE;ICE;;;151.32;;151.32;;
Open;Dividends;USD;2026-07-09;TSM;TSM;;;281.8;;281.8;;
Open;Dividends;USD;2026-07-13;BABA;BABA;;;525.0;;525.0;;
Open;Dividends;USD;2026-08-03;FCX;FCX;;;6.75;;6.75;;
Open;Dividends;USD;2026-08-03;FCX;FCX;;;68.25;;68.25;;
Open;Dividends;USD;2026-08-25;FAST;FAST;;;26.0;;26.0;;
Open;Dividends;USD;2026-08-25;NVO;NVO;;;115.84;;115.84;;
Open;Dividends;USD;2026-09-14;GOOG;GOOG;;;44.0;;44.0;;
Open;Dividends;USD;2026-09-18;IVV;IVV;;;220.26;;220.26;;
Open;Dividends;USD;2026-09-22;UNH;UNH;;;464.0;;464.0;;
Open;Dividends;USD;2026-09-23;BHP;BHP;;;2360.83;;2360.83;;
Open;Dividends;USD;2026-09-25;NOV;NOV;;;27.0;;27.0;;
Open;Dividends;USD;2026-09-28;META;META;;;105.0;;105.0;;
Open;Dividends;USD;2026-09-30;ICE;ICE;;;156.0;;156.0;;
Open;Dividends;USD;2026-10-08;TSM;TSM;;;328.88;;328.88;;
Open;Dividends;USD;2026-10-14;H78;H78;;;80.0;;80.0;;
Open;Dividends;USD;2026-10-15;SOUHY;SOUHY;;;74.52;;74.52;;
Open;Dividends;USD;2026-11-02;FCX;FCX;;;70.2;;70.2;;
Open;Dividends;USD;2026-11-02;FCX;FCX;;;4.8;;4.8;;
Open;Dividends;USD;2026-11-25;FAST;FAST;;;22.88;;22.88;;
Open;Dividends;USD;2026-11-25;FAST;FAST;;;3.12;;3.12;;
Open;Dividends;USD;2026-12-14;GOOG;GOOG;;;44.0;;44.0;;
Open;Dividends;USD;2026-12-15;UNH;UNH;;;464.0;;464.0;;
Open;Dividends;USD;2026-12-18;IVV;IVV;;;275.89;;275.89;;
Open;Dividends;USD;2026-12-18;NOV;NOV;;;27.0;;27.0;;
Open;Trades;EUR;2025-10-22;MC;MC;Stocks;618.7;-6187.0;10.0;-6714.440370299;-3.851265;O
Open;Trades;EUR;2025-10-22;RMS;RMS;Stocks;2194.0;-6582.0;3.0;-7143.114032214;-4.08629;O
Open;Trades;GBP;2025-10-17;RR.;RR.;Stocks;11.025;-1102.5;100.0;-1413.18229059;-6.538600281;O
Open;Trades;HKD;2025-03-26;1810;1810;Stocks;53.35;-10670.0;200.0;-1361.5073754700002;-31.90695;O
Open;Trades;HKD;2025-06-30;2888;2888;Stocks;134.1;13410.0;-100.0;1711.13532381;-33.70307;C
Open;Trades;SGD;2025-05-01;C38U;C38U.DIST;Stocks;0.0;0.0;-0.2924;0.0;0.0;C
Open;Trades;USD;2025-01-30;BABA;BABA;Stocks;101.3;20260.0;-200.0;20260.0;-1.1039425;"C;P"
Open;Trades;USD;2025-02-14;BABA;BABA;Stocks;105.0;52500.0;-500.0;52500.0;-1.5425;"A;C"
Open;Trades;USD;2025-02-21;BABA;BABA;Stocks;120.0;48000.0;-400.0;48000.0;-1.4008;"A;C"
Open;Trades;USD;2025-02-21;BABA;BABA;Stocks;114.0;-22800.0;200.0;-22800.0;0.0;"Ex;O"
Open;Trades;USD;2025-03-20;BABA;BABA;Stocks;77.5;-7750.0;100.0;-7750.0;0.0;"Ex;O"
Open;Trades;USD;2025-09-11;BABA;BABA;Stocks;151.0;75500.0;-500.0;75500.0;-1.34528625;C
Open;Trades;USD;2025-10-17;FAST;FAST;Stocks;42.17;-4217.0;100.0;-4217.0;-0.24245725;"O;P"
Open;Trades;USD;2025-01-13;ICE;ICE;Stocks;155.0;-46500.0;300.0;-46500.0;0.0;"A;O"
Open;Trades;USD;2025-07-03;MSFT;MSFT;Stocks;500.0;100000.0;-200.0;100000.0;-0.5181145;C
Open;Trades;USD;2025-03-27;TSM;TSM;Stocks;185.0;-185000.0;1000.0;-185000.0;0.0;"A;O"
Open;Trades;USD;2025-07-03;TSM;TSM;Stocks;236.2;70860.0;-300.0;70860.0;-0.80717175;"C;P"
Open;Trades;EUR;2025-09-03;RMS;RMS 19JUN26 2040 P;Equity and Index Options;170.0;17000.0;-1.0;18449.246209;-1.14;O
Open;Trades;EUR;2025-07-15;RI;RI 20MAR26 93 P;Equity and Index Options;9.3;930.0;-1.0;1009.28229261;-1.14;O
Open;Trades;EUR;2025-03-26;SAP;SAP 16MAY25 235 P;Equity and Index Options;5.35;535.0;-1.0;580.608630695;-1.17;O
Open;Trades;EUR;2025-05-16;SAP;SAP 16MAY25 235 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;EUR;2025-08-15;SAP;SAP 20MAR26 220 P;Equity and Index Options;9.9;990.0;-1.0;1074.39727923;-1.17;O
Open;Trades;EUR;2025-08-08;SAP;SAP 20MAR26 240 P;Equity and Index Options;13.8;1380.0;-1.0;1497.64469226;-1.17;O
Open;Trades;EUR;2025-03-21;SAP;SAP 21MAR25 220 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-03-21;AMZN;AMZN 21MAR25 190 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-01-17;BABA;BABA 17JAN25 95 C;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-01-30;BABA;BABA 14FEB25 105 C;Equity and Index Options;3.27;1635.0;-5.0;1635.0;-3.585653;"O;P"
Open;Trades;USD;2025-02-14;BABA;BABA 14FEB25 105 C;Equity and Index Options;0.0;0.0;5.0;0.0;0.0;"A;C"
Open;Trades;USD;2025-02-11;BABA;BABA 21FEB25 114 C;Equity and Index Options;5.87;-1174.0;2.0;-1174.0;-1.4155;"O;P"
Open;Trades;USD;2025-02-21;BABA;BABA 21FEB25 114 C;Equity and Index Options;0.0;0.0;-2.0;0.0;0.0;"C;Ex"
Open;Trades;USD;2025-02-11;BABA;BABA 21FEB25 120 C;Equity and Index Options;3.58;1432.0;-4.0;1432.0;-2.8819696;"O;P"
Open;Trades;USD;2025-02-21;BABA;BABA 21FEB25 120 C;Equity and Index Options;0.0;0.0;4.0;0.0;0.0;"A;C"
Open;Trades;USD;2025-03-20;BABA;BABA 21MAR25 77.5 C;Equity and Index Options;0.0;0.0;-1.0;0.0;0.0;"C;Ex"
Open;Trades;USD;2025-05-13;BABA;BABA 16MAY25 140 C;Equity and Index Options;1.73;1730.0;-10.0;1730.0;-4.655494;O
Open;Trades;USD;2025-05-16;BABA;BABA 16MAY25 140 C;Equity and Index Options;0.0;0.0;10.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-08-13;BABA;BABA 15AUG25 127 C;Equity and Index Options;2.04;1020.0;-5.0;1020.0;-2.2712;O
Open;Trades;USD;2025-08-15;BABA;BABA 15AUG25 127 C;Equity and Index Options;0.0;0.0;5.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-12-02;BABA;BABA 12DEC25 152.5 P;Equity and Index Options;1.41;282.0;-2.0;282.0;-0.83378;O
Open;Trades;USD;2025-12-12;BABA;BABA 12DEC25 152.5 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-07-15;CPRT;CPRT 20MAR26 45 P;Equity and Index Options;3.2;960.0;-3.0;960.0;0.88068;O
Open;Trades;USD;2025-12-10;GOOG;GOOG 12DEC25 330 C;Equity and Index Options;0.53;212.0;-4.0;212.0;-2.66756;"O;P"
Open;Trades;USD;2025-12-12;GOOG;GOOG 12DEC25 330 C;Equity and Index Options;0.0;0.0;4.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-01-13;ICE;ICE 17JAN25 155 P;Equity and Index Options;0.0;0.0;3.0;0.0;0.0;"A;C"
Open;Trades;USD;2025-02-14;META;META 21FEB25 735 C;Equity and Index Options;7.7;1540.0;-2.0;1540.0;-1.458892;"O;P"
Open;Trades;USD;2025-02-21;META;META 21FEB25 735 C;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-11-19;META;META 21NOV25 585 P;Equity and Index Options;8.1;810.0;-1.0;810.0;-1.04869;O
Open;Trades;USD;2025-11-21;META;META 21NOV25 585 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-07-15;NVO;NVO 20MAR26 65 P;Equity and Index Options;6.74;1348.0;-2.0;1348.0;-0.89288;O
Open;Trades;USD;2025-02-19;TSM;TSM 28MAR25 185 P;Equity and Index Options;3.4;3400.0;-10.0;3400.0;-8.07492;O
Open;Trades;USD;2025-03-27;TSM;TSM 28MAR25 185 P;Equity and Index Options;0.0;0.0;10.0;0.0;0.0;"A;C"
Open;Trades;USD;2025-05-13;TSM;TSM 16MAY25 197.5 C;Equity and Index Options;1.3;1300.0;-10.0;1300.0;-4.34354;O
Open;Trades;USD;2025-05-16;TSM;TSM 16MAY25 197.5 C;Equity and Index Options;0.0;0.0;10.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-11-17;TSM;TSM 21NOV25 272.5 P;Equity and Index Options;1.98;198.0;-1.0;198.0;-1.04869;O
Open;Trades;USD;2025-11-21;TSM;TSM 21NOV25 272.5 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-12-02;TSM;TSM 05DEC25 300 C;Equity and Index Options;1.35;270.0;-2.0;270.0;-1.33378;O
Open;Trades;USD;2025-12-05;TSM;TSM 05DEC25 300 C;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-12-09;TSM;TSM 12DEC25 307.5 C;Equity and Index Options;1.94;388.0;-2.0;388.0;-1.33378;O
Open;Trades;USD;2025-12-12;TSM;TSM 12DEC25 307.5 C;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-12-09;TSM;TSM 19DEC25 312.5 C;Equity and Index Options;3.15;630.0;-2.0;630.0;-0.77378;O
Open;Trades;USD;2025-12-19;TSM;TSM 19DEC25 312.5 C;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2025-08-15;TSM;TSM 20MAR26 230 P;Equity and Index Options;18.79;1879.0;-1.0;1879.0;-1.05424;O
Open;Trades;USD;2025-09-23;UNH;UNH 20FEB26 350 P;Equity and Index Options;32.8;3280.0;-1.0;3280.0;-1.05344;O
Open;Trades;USD;2025-10-29;UNH;UNH 20FEB26 350 P;Equity and Index Options;22.95;2295.0;-1.0;2295.0;-1.04869;O
Open;Corporate Actions;SGD;2025-05-02;C38U;C38U.DIST;Stocks;;0.0;37.2924;0.0;;
Open;Corporate Actions;SGD;2025-05-14;C38U;C38U;Stocks;;0.0;37.0;0.0;;
Open;Corporate Actions;SGD;2025-05-14;C38U;C38U.DIST;Stocks;;0.0;-37.0;0.0;;
Open;Transaction Fees;EUR;2025-10-22;MC;MC;Stocks;618.7;-24.75;0.0;-26.85993198075;;
Open;Transaction Fees;EUR;2025-10-22;RMS;RMS;Stocks;2194.0;-26.33;0.0;-28.574626628409998;;
Open;Transaction Fees;GBP;2025-10-17;RR.;RR.;Stocks;11.025;-5.5125;0.0;-7.065911452950001;;
Open;Transaction Fees;HKD;2025-03-26;1810;1810;Stocks;53.35;-11.304095;0.0;-1.442418811200895;;
Open;Transaction Fees;HKD;2025-06-30;2888;2888;Stocks;134.1;-14.382185;0.0;-1.8351875307285852;;
Open;Withholding Tax;EUR;2025-12-04;MC;MC;;;-13.75;;-14.922184433750001;;
Open;Withholding Tax;HKD;2025-01-24;1398;1398;;;-93.17;;-11.888626257970001;;
Open;Withholding Tax;HKD;2025-01-27;939;939;;;-85.25;;-10.878022845250001;;
Open;Withholding Tax;HKD;2025-05-28;939;939;;;-88.71;;-11.31952383111;;
Open;Withholding Tax;HKD;2025-06-27;386;386;;;-30.46;;-3.8867398928600005;;
Open;Withholding Tax;HKD;2025-06-30;2318;2318;;;-88.13;;-11.24551499533;;
Open;Withholding Tax;HKD;2025-07-24;857;857;;;-54.54;;-6.959382592140001;;
Open;Withholding Tax;HKD;2025-07-30;3968;3968;;;-94.82;;-12.09916863562;;
Open;Withholding Tax;HKD;2025-07-31;390;390;;;-194.8;;-24.856760706800003;;
Open;Withholding Tax;HKD;2025-08-22;1398;1398;;;-108.23;;-13.810303959430001;;
Open;Withholding Tax;USD;2025-02-03;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2025-03-13;MSFT;MSFT;;;-49.8;;-49.8;;
Open;Withholding Tax;USD;2025-03-17;GOOG;GOOG;;;-24.0;;-24.0;;
Open;Withholding Tax;USD;2025-03-21;IVV;IVV;;;-51.84;;-51.84;;
Open;Withholding Tax;USD;2025-03-21;IVV;IVV;;;-1.09;;-1.09;;
Open;Withholding Tax;USD;2025-03-26;META;META;;;-31.5;;-31.5;;
Open;Withholding Tax;USD;2025-03-28;NOV;NOV;;;-6.75;;-6.75;;
Open;Withholding Tax;USD;2025-03-31;ICE;ICE;;;-43.2;;-43.2;;
Open;Withholding Tax;USD;2025-05-01;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2025-06-12;MSFT;MSFT;;;-49.8;;-49.8;;
Open;Withholding Tax;USD;2025-06-13;NOV;NOV;;;-18.9;;-18.9;;
Open;Withholding Tax;USD;2025-06-16;GOOG;GOOG;;;-25.2;;-25.2;;
Open;Withholding Tax;USD;2025-06-20;IVV;IVV;;;-56.01;;-56.01;;
Open;Withholding Tax;USD;2025-06-26;META;META;;;-31.5;;-31.5;;
Open;Withholding Tax;USD;2025-06-27;NOV;NOV;;;-6.75;;-6.75;;
Open;Withholding Tax;USD;2025-06-30;ICE;ICE;;;-43.2;;-43.2;;
Open;Withholding Tax;USD;2025-07-10;TSM;TSM;;;-163.86;;-163.86;;
Open;Withholding Tax;USD;2025-08-01;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2025-09-15;GOOG;GOOG;;;-25.2;;-25.2;;
Open;Withholding Tax;USD;2025-09-19;IVV;IVV;;;-59.84;;-59.84;;
Open;Withholding Tax;USD;2025-09-26;NOV;NOV;;;-6.75;;-6.75;;
Open;Withholding Tax;USD;2025-09-29;META;META;;;-31.5;;-31.5;;
Open;Withholding Tax;USD;2025-09-30;ICE;ICE;;;-43.2;;-43.2;;
Open;Withholding Tax;USD;2025-10-09;TSM;TSM;;;-120.83;;-120.83;;
Open;Withholding Tax;USD;2025-11-03;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2025-11-25;FAST;FAST;;;-6.6;;-6.6;;
Open;Withholding Tax;USD;2025-12-15;GOOG;GOOG;;;-25.2;;-25.2;;
Open;Withholding Tax;USD;2025-12-19;IVV;IVV;;;-72.41;;-72.41;;
Open;Withholding Tax;USD;2025-12-19;NOV;NOV;;;-0.88;;-0.88;;
Open;Withholding Tax;USD;2025-12-19;NOV;NOV;;;-5.87;;-5.87;;
Open;Withholding Tax;USD;2025-12-23;META;META;;;-31.5;;-31.5;;
Open;Withholding Tax;USD;2025-12-31;ICE;ICE;;;-43.2;;-43.2;;
Open;Dividends;CNH;2025-07-31;3188;3188;;;530.0;;78.94543768;;
Open;Dividends;EUR;2025-12-04;MC;MC;;;55.0;;59.688737735000004;;
Open;Dividends;HKD;2025-01-24;1398;1398;;;931.74;;118.89136663734001;;
Open;Dividends;HKD;2025-01-27;939;939;;;852.52;;108.78278048132;;
Open;Dividends;HKD;2025-03-19;14;14;;;810.0;;103.35716721000001;;
Open;Dividends;HKD;2025-03-20;16;16;;;4275.0;;545.4961602750001;;
Open;Dividends;HKD;2025-04-23;808;808;;;1120.0;;142.91361392000002;;
Open;Dividends;HKD;2025-04-25;5;5;;;6698.42;;854.7280444232201;;
Open;Dividends;HKD;2025-05-08;1972;1972;;;4256.0;;543.0717328960001;;
Open;Dividends;HKD;2025-05-19;2888;2888;;;277.72;;35.437472194520005;;
Open;Dividends;HKD;2025-05-28;939;939;;;887.1;;113.19523831110001;;
Open;Dividends;HKD;2025-05-29;215;215;;;2605.0;;332.401753805;;
Open;Dividends;HKD;2025-05-30;2800;2800;;;319.22;;40.73293199602001;;
Open;Dividends;HKD;2025-05-30;2800;2800;;;10.78;;1.37554353398;;
Open;Dividends;HKD;2025-05-30;700;700;;;2727.0;;347.969129607;;
Open;Dividends;HKD;2025-06-12;1299;1299;;;785.88;;100.27942045308001;;
Open;Dividends;HKD;2025-06-12;27;27;;;500.0;;63.800720500000004;;
Open;Dividends;HKD;2025-06-13;66;66;;;445.0;;56.78264124500001;;
Open;Dividends;HKD;2025-06-20;1883;1883;;;1280.0;;163.32984448000002;;
Open;Dividends;HKD;2025-06-20;5;5;;;1881.53;;240.08593928473002;;
Open;Dividends;HKD;2025-06-27;386;386;;;304.6;;38.867398928600004;;
Open;Dividends;HKD;2025-06-30;2318;2318;;;881.33;;112.45897799653001;;
Open;Dividends;HKD;2025-07-24;857;857;;;545.4;;69.5938259214;;
Open;Dividends;HKD;2025-07-30;2828;2828;;;520.0;;66.35274932;;
Open;Dividends;HKD;2025-07-30;3968;3968;;;133.58;;17.04500048878;;
Open;Dividends;HKD;2025-07-30;3968;3968;;;961.35;;122.66964530535002;;
Open;Dividends;HKD;2025-07-31;390;390;;;1948.0;;248.56760706800003;;
Open;Dividends;HKD;2025-08-22;1398;1398;;;1082.3;;138.10303959430001;;
Open;Dividends;HKD;2025-09-09;14;14;;;270.0;;34.45238907;;
Open;Dividends;HKD;2025-09-16;66;66;;;36.12;;4.60896404892;;
Open;Dividends;HKD;2025-09-16;66;66;;;173.88;;22.18733856108;;
Open;Dividends;HKD;2025-09-18;808;808;;;1170.0;;149.29368597;;
Open;Dividends;HKD;2025-09-26;5;5;;;1866.43;;238.15915752563004;;
Open;Dividends;HKD;2025-09-30;2888;2888;;;26.82;;3.4222706476200004;;
Open;Dividends;SGD;2025-02-28;HMN;HMN;;;1.24;;0.95251308288;;
Open;Dividends;SGD;2025-02-28;HMN;HMN;;;0.24;;0.18435737087999998;;
Open;Dividends;SGD;2025-02-28;HMN;HMN;;;0.45;;0.34567007040000003;;
Open;Dividends;SGD;2025-02-28;HMN;HMN;;;0.49;;0.37639629888;;
Open;Dividends;SGD;2025-03-21;C38U;C38U;;;0.46;;0.35335162752;;
Open;Dividends;SGD;2025-03-21;C38U;C38U;;;0.06;;0.046089342719999996;;
Open;Dividends;SGD;2025-03-21;C38U;C38U;;;5.33;;4.09426994496;;
Open;Dividends;SGD;2025-03-21;C38U;C38U;;;0.24;;0.18435737087999998;;
Open;Dividends;SGD;2025-04-16;D05;D05;;;132.0;;101.396553984;;
Open;Dividends;SGD;2025-05-09;O39;O39;;;328.0;;251.955073536;;
Open;Dividends;SGD;2025-05-09;O39;O39;;;128.0;;98.323931136;;
Open;Dividends;SGD;2025-05-13;9CI;9CI;;;144.0;;110.614422528;;
Open;Dividends;SGD;2025-05-13;BS6;BS6;;;840.0;;645.25079808;;
Open;Dividends;SGD;2025-05-15;F34;F34;;;900.0;;691.3401408;;
Open;Dividends;SGD;2025-05-27;D05;D05;;;132.0;;101.396553984;;
Open;Dividends;SGD;2025-05-27;D05;D05;;;33.0;;25.349138496;;
Open;Dividends;SGD;2025-08-21;O39;O39;;;328.0;;251.955073536;;
Open;Dividends;SGD;2025-08-25;D05;D05;;;132.0;;101.396553984;;
Open;Dividends;SGD;2025-08-25;D05;D05;;;33.0;;25.349138496;;
Open;Dividends;SGD;2025-08-28;F34;F34;;;360.0;;276.53605632;;
Open;Dividends;SGD;2025-08-29;HMN;HMN;;;0.33;;0.25349138496;;
Open;Dividends;SGD;2025-08-29;HMN;HMN;;;1.18;;0.9064237401599999;;
Open;Dividends;SGD;2025-08-29;HMN;HMN;;;0.21;;0.16131269952;;
Open;Dividends;SGD;2025-09-18;C38U;C38U;;;0.73;;0.56075366976;;
Open;Dividends;SGD;2025-09-18;C38U;C38U;;;0.33;;0.25349138496;;
Open;Dividends;SGD;2025-09-18;C38U;C38U;;;14.41;;11.06912380992;;
Open;Dividends;SGD;2025-11-24;D05;D05;;;132.0;;101.396553984;;
Open;Dividends;SGD;2025-11-24;D05;D05;;;33.0;;25.349138496;;
Open;Dividends;USD;2025-02-03;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2025-03-13;MSFT;MSFT;;;166.0;;166.0;;
Open;Dividends;USD;2025-03-17;GOOG;GOOG;;;80.0;;80.0;;
Open;Dividends;USD;2025-03-21;IVV;IVV;;;172.81;;172.81;;
Open;Dividends;USD;2025-03-21;IVV;IVV;;;3.64;;3.64;;
Open;Dividends;USD;2025-03-26;META;META;;;105.0;;105.0;;
Open;Dividends;USD;2025-03-27;BHP;BHP;;;1182.53;;1182.53;;
Open;Dividends;USD;2025-03-28;NOV;NOV;;;22.5;;22.5;;
Open;Dividends;USD;2025-03-31;ICE;ICE;;;144.0;;144.0;;
Open;Dividends;USD;2025-04-03;SOUHY;SOUHY;;;0.34;;0.34;;
Open;Dividends;USD;2025-04-03;SOUHY;SOUHY;;;46.61;;46.61;;
Open;Dividends;USD;2025-04-23;9618;9618;;;9.5;;9.5;;
Open;Dividends;USD;2025-05-01;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2025-05-14;H78;H78;;;170.0;;170.0;;
Open;Dividends;USD;2025-06-12;MSFT;MSFT;;;166.0;;166.0;;
Open;Dividends;USD;2025-06-13;NOV;NOV;;;63.0;;63.0;;
Open;Dividends;USD;2025-06-16;GOOG;GOOG;;;84.0;;84.0;;
Open;Dividends;USD;2025-06-20;IVV;IVV;;;186.7;;186.7;;
Open;Dividends;USD;2025-06-26;META;META;;;105.0;;105.0;;
Open;Dividends;USD;2025-06-27;NOV;NOV;;;22.5;;22.5;;
Open;Dividends;USD;2025-06-30;ICE;ICE;;;144.0;;144.0;;
Open;Dividends;USD;2025-07-10;BABA;BABA;;;1050.0;;1050.0;;
Open;Dividends;USD;2025-07-10;BABA;BABA;;;950.0;;950.0;;
Open;Dividends;USD;2025-07-10;TSM;TSM;;;780.3;;780.3;;
Open;Dividends;USD;2025-08-01;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2025-09-15;GOOG;GOOG;;;84.0;;84.0;;
Open;Dividends;USD;2025-09-19;IVV;IVV;;;199.47;;199.47;;
Open;Dividends;USD;2025-09-25;BHP;BHP;;;3.6;;3.6;;
Open;Dividends;USD;2025-09-25;BHP;BHP;;;1433.52;;1433.52;;
Open;Dividends;USD;2025-09-26;NOV;NOV;;;22.5;;22.5;;
Open;Dividends;USD;2025-09-29;META;META;;;105.0;;105.0;;
Open;Dividends;USD;2025-09-30;ICE;ICE;;;144.0;;144.0;;
Open;Dividends;USD;2025-10-09;TSM;TSM;;;575.38;;575.38;;
Open;Dividends;USD;2025-10-15;H78;H78;;;60.0;;60.0;;
Open;Dividends;USD;2025-10-16;SOUHY;SOUHY;;;0.13;;0.13;;
Open;Dividends;USD;2025-10-16;SOUHY;SOUHY;;;35.8;;35.8;;
Open;Dividends;USD;2025-11-03;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2025-11-25;FAST;FAST;;;22.0;;22.0;;
Open;Dividends;USD;2025-12-15;GOOG;GOOG;;;84.0;;84.0;;
Open;Dividends;USD;2025-12-19;IVV;IVV;;;241.36;;241.36;;
Open;Dividends;USD;2025-12-19;NOV;NOV;;;2.93;;2.93;;
Open;Dividends;USD;2025-12-19;NOV;NOV;;;19.58;;19.58;;
Open;Dividends;USD;2025-12-23;META;META;;;105.0;;105.0;;
Open;Dividends;USD;2025-12-31;ICE;ICE;;;144.0;;144.0;;
Open;Trades;HKD;2024-03-24;1299;1299;Stocks;55.2;-33120.0;600.0;-4226.159725920001;-61.43992;O
Open;Trades;HKD;2024-12-27;3968;3968;Stocks;39.7;-19850.0;500.0;-2532.88860385;-41.68725;O
Open;Trades;SGD;2024-09-09;C38U;C38UNR;Stocks;0.0;0.0;-0.36;0.0;0.0;C
Open;Trades;SGD;2024-05-16;F34;F34;Stocks;3.16;-3160.0;1000.0;-2427.37204992;-3.90576;O
Open;Trades;USD;2024-12-13;AMZN;AMZN;Stocks;200.0;120000.0;-600.0;120000.0;-3.4356;"A;C"
Open;Trades;USD;2024-12-13;AMZN;AMZN;Stocks;205.0;-61500.0;300.0;-61500.0;0.0;"Ex;O"
Open;Trades;USD;2024-05-03;BABA;BABA;Stocks;78.0;15600.0;-200.0;15600.0;-0.1248;"A;C"
Open;Trades;USD;2024-05-10;BABA;BABA;Stocks;80.0;8000.0;-100.0;8000.0;0.0;"A;C"
Open;Trades;USD;2024-09-19;BABA;BABA;Stocks;87.83;43915.0;-500.0;43915.0;-2.58112325;"C;P"
Open;Trades;EUR;2024-11-15;SAP;SAP 21MAR25 220 P;Equity and Index Options;12.7;1270.0;-1.0;1378.26721679;-1.17;O
Open;Trades;GBP;2024-06-03;RR.;RR. 20DEC24 4.8 P;Equity and Index Options;0.52;520.0;-1.0;666.53495792;-1.4;O
Open;Trades;GBP;2024-12-20;RR.;RR. 20DEC24 4.8 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-01-19;AMZN;AMZN 19JAN24 132.5 P;Equity and Index Options;0.0;0.0;8.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-06-21;AMZN;AMZN 21JUN24 90 P;Equity and Index Options;0.0;0.0;10.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-06-21;AMZN;AMZN 21JUN24 127.5 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-11-01;AMZN;AMZN 13DEC24 200 C;Equity and Index Options;6.98;4188.0;-6.0;4188.0;-4.3424664;"O;P"
Open;Trades;USD;2024-12-13;AMZN;AMZN 13DEC24 200 C;Equity and Index Options;0.0;0.0;6.0;0.0;0.0;"A;C"
Open;Trades;USD;2024-11-25;AMZN;AMZN 13DEC24 205 C;Equity and Index Options;2.86;-858.0;3.0;-858.0;-2.10465;O
Open;Trades;USD;2024-12-13;AMZN;AMZN 13DEC24 205 C;Equity and Index Options;0.0;0.0;-3.0;0.0;0.0;"C;Ex"
Open;Trades;USD;2024-05-15;AMZN;AMZN 20DEC24 190 P;Equity and Index Options;16.8;1680.0;-1.0;1680.0;-1.05308;O
Open;Trades;USD;2024-12-20;AMZN;AMZN 20DEC24 190 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-05-15;AMZN;AMZN 21MAR25 190 P;Equity and Index Options;19.45;1945.0;-1.0;1945.0;-0.8152;O
Open;Trades;USD;2024-04-26;BABA;BABA 03MAY24 78 C;Equity and Index Options;0.41;82.0;-2.0;82.0;-1.379936;O
Open;Trades;USD;2024-05-03;BABA;BABA 03MAY24 78 C;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2024-04-26;BABA;BABA 10MAY24 80 C;Equity and Index Options;0.46;46.0;-1.0;46.0;-1.040008;O
Open;Trades;USD;2024-05-10;BABA;BABA 10MAY24 80 C;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2024-06-12;BABA;BABA 21JUN24 83 C;Equity and Index Options;0.27;135.0;-5.0;135.0;-3.451953;O
Open;Trades;USD;2024-12-18;BABA;BABA 17JAN25 95 C;Equity and Index Options;1.12;112.0;-1.0;112.0;-0.9898536;O
Open;Trades;USD;2024-12-18;BABA;BABA 21MAR25 77.5 C;Equity and Index Options;12.18;-1218.0;1.0;-1218.0;-0.98395;O
Open;Trades;USD;2024-06-21;BABA;BABA 21JUN24 83 C;Equity and Index Options;0.0;0.0;5.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-06-10;CPRT;CPRT 15NOV24 52.5 P;Equity and Index Options;2.3;460.0;-2.0;460.0;0.587932;O
Open;Trades;USD;2024-11-15;CPRT;CPRT 15NOV24 52.5 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-06-21;GOOG;GOOG 21JUN24 105 P;Equity and Index Options;0.0;0.0;5.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-06-21;GOOG;GOOG 21JUN24 110 P;Equity and Index Options;0.0;0.0;5.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-06-21;GOOG;GOOG 21JUN24 115 P;Equity and Index Options;0.0;0.0;5.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-06-21;GOOG;GOOG 21JUN24 132.5 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-12-13;ICE;ICE 17JAN25 155 P;Equity and Index Options;2.85;855.0;-3.0;855.0;0.886011;O
Open;Trades;USD;2024-01-19;MSFT;MSFT 19JAN24 245 P;Equity and Index Options;0.0;0.0;4.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-11-14;MSFT;MSFT 06DEC24 445 C;Equity and Index Options;2.0;200.0;-1.0;200.0;-1.0499;O
Open;Trades;USD;2024-12-06;MSFT;MSFT 06DEC24 445 C;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-10-31;MSFT;MSFT 13DEC24 385 P;Equity and Index Options;5.8;1160.0;-2.0;1160.0;-0.943728;O
Open;Trades;USD;2024-12-13;MSFT;MSFT 13DEC24 385 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2024-11-22;TSM;TSM 20DEC24 190 P;Equity and Index Options;7.33;1466.0;-2.0;1466.0;-1.4494348;"O;P"
Open;Trades;USD;2024-12-20;TSM;TSM 20DEC24 190 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Corporate Actions;SGD;2024-04-22;D05;D05;Stocks;;0.0;20.0;0.0;;
Open;Corporate Actions;SGD;2024-04-30;D05;D05;Stocks;;0.0;20.0;0.0;;
Open;Corporate Actions;SGD;2024-04-30;D05;D05;Stocks;;0.0;-20.0;0.0;;
Open;Corporate Actions;SGD;2024-09-10;C38U;C38U;Stocks;;0.0;10.36;0.0;;
Open;Corporate Actions;SGD;2024-10-07;C38U;C38UNR;Stocks;;0.0;-10.0;0.0;;
Open;Transaction Fees;HKD;2024-03-24;1299;1299;Stocks;55.2;-34.94392;0.0;-4.45889454618872;;
Open;Transaction Fees;HKD;2024-12-27;3968;3968;Stocks;39.7;-20.565725;0.0;-2.6242161452097252;;
Open;Withholding Tax;HKD;2024-07-26;2318;2318;;;-82.34;;-10.506702651940001;;
Open;Withholding Tax;HKD;2024-07-26;386;386;;;-43.88;;-5.5991512310800005;;
Open;Withholding Tax;HKD;2024-07-29;857;857;;;-50.57;;-6.452804871370001;;
Open;Withholding Tax;HKD;2024-08-02;939;939;;;-175.36;;-22.376188693760003;;
Open;Withholding Tax;HKD;2024-08-08;390;390;;;-230.1;;-29.3610915741;;
Open;Withholding Tax;HKD;2024-08-19;1398;1398;;;-201.43;;-25.702758260630002;;
Open;Withholding Tax;HKD;2024-09-26;386;386;;;-31.86;;-4.06538191026;;
Open;Withholding Tax;HKD;2024-10-18;2318;2318;;;-51.02;;-6.5102255198200005;;
Open;Withholding Tax;HKD;2024-10-28;857;857;;;-48.07;;-6.13380126887;;
Open;Withholding Tax;USD;2024-02-01;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2024-03-14;MSFT;MSFT;;;-45.0;;-45.0;;
Open;Withholding Tax;USD;2024-03-26;META;META;;;-30.0;;-30.0;;
Open;Withholding Tax;USD;2024-03-27;IVV;IVV;;;-49.96;;-49.96;;
Open;Withholding Tax;USD;2024-03-28;NOV;NOV;;;-4.5;;-4.5;;
Open;Withholding Tax;USD;2024-05-01;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2024-06-13;MSFT;MSFT;;;-45.0;;-45.0;;
Open;Withholding Tax;USD;2024-06-17;GOOG;GOOG;;;-24.0;;-24.0;;
Open;Withholding Tax;USD;2024-06-17;IVV;IVV;;;-48.33;;-48.33;;
Open;Withholding Tax;USD;2024-06-26;META;META;;;-30.0;;-30.0;;
Open;Withholding Tax;USD;2024-06-28;NOV;NOV;;;-6.75;;-6.75;;
Open;Withholding Tax;USD;2024-08-01;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2024-09-12;MSFT;MSFT;;;-45.0;;-45.0;;
Open;Withholding Tax;USD;2024-09-16;GOOG;GOOG;;;-24.0;;-24.0;;
Open;Withholding Tax;USD;2024-09-26;META;META;;;-30.0;;-30.0;;
Open;Withholding Tax;USD;2024-09-27;NOV;NOV;;;-6.75;;-6.75;;
Open;Withholding Tax;USD;2024-09-30;IVV;IVV;;;-67.04;;-67.04;;
Open;Withholding Tax;USD;2024-11-01;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2024-12-12;MSFT;MSFT;;;-49.8;;-49.8;;
Open;Withholding Tax;USD;2024-12-16;GOOG;GOOG;;;-24.0;;-24.0;;
Open;Withholding Tax;USD;2024-12-20;IVV;IVV;;;-64.03;;-64.03;;
Open;Withholding Tax;USD;2024-12-20;NOV;NOV;;;-6.75;;-6.75;;
Open;Withholding Tax;USD;2024-12-27;META;META;;;-30.0;;-30.0;;
Open;Dividends;CNH;2024-07-31;3188;3188;;;480.0;;71.49775488;;
Open;Dividends;HKD;2024-03-20;16;16;;;4275.0;;545.4961602750001;;
Open;Dividends;HKD;2024-03-22;14;14;;;810.0;;103.35716721000001;;
Open;Dividends;HKD;2024-04-17;808;808;;;1328.0;;169.45471364800002;;
Open;Dividends;HKD;2024-04-25;5;5;;;5119.61;;653.26961335801;;
Open;Dividends;HKD;2024-04-25;5;5;;;703.64;;89.78547794524;;
Open;Dividends;HKD;2024-04-26;27;27;;;300.0;;38.2804323;;
Open;Dividends;HKD;2024-05-02;1972;1972;;;4032.0;;514.4890101120001;;
Open;Dividends;HKD;2024-05-17;2888;2888;;;210.1;;26.8090627541;;
Open;Dividends;HKD;2024-05-27;215;215;;;2605.0;;332.401753805;;
Open;Dividends;HKD;2024-05-31;2800;2800;;;41.55;;5.30183987355;;
Open;Dividends;HKD;2024-05-31;2800;2800;;;183.45;;23.40848435145;;
Open;Dividends;HKD;2024-05-31;700;700;;;2060.4;;262.9100090364;;
Open;Dividends;HKD;2024-06-13;1883;1883;;;1930.0;;246.27078113000002;;
Open;Dividends;HKD;2024-06-14;1299;1299;;;714.42;;91.16102147922;;
Open;Dividends;HKD;2024-06-21;5;5;;;5808.32;;741.15000178912;;
Open;Dividends;HKD;2024-07-16;66;66;;;16.91;;2.15774036731;;
Open;Dividends;HKD;2024-07-16;66;66;;;428.09;;54.62490087769;;
Open;Dividends;HKD;2024-07-26;2318;2318;;;741.05;;94.55904785305;;
Open;Dividends;HKD;2024-07-26;2318;2318;;;823.39;;105.06575050499;;
Open;Dividends;HKD;2024-07-26;2318;2318;;;-741.05;;-94.55904785305;;
Open;Dividends;HKD;2024-07-26;386;386;;;438.8;;55.991512310800005;;
Open;Dividends;HKD;2024-07-29;857;857;;;505.74;;64.53315277134;;
Open;Dividends;HKD;2024-07-30;2828;2828;;;36.4;;4.6446924524;;
Open;Dividends;HKD;2024-07-30;2828;2828;;;223.6;;28.531682207600003;;
Open;Dividends;HKD;2024-08-02;939;939;;;1753.57;;223.75805889437;;
Open;Dividends;HKD;2024-08-08;390;390;;;2301.0;;293.61091574100004;;
Open;Dividends;HKD;2024-08-19;1398;1398;;;2014.29;;257.02630659189003;;
Open;Dividends;HKD;2024-09-09;215;215;;;1140.0;;145.46564274000002;;
Open;Dividends;HKD;2024-09-16;808;808;;;1276.0;;162.819438716;;
Open;Dividends;HKD;2024-09-17;66;66;;;72.66;;9.27152070306;;
Open;Dividends;HKD;2024-09-17;66;66;;;137.34;;17.524781906940003;;
Open;Dividends;HKD;2024-09-20;14;14;;;270.0;;34.45238907;;
Open;Dividends;HKD;2024-09-25;1299;1299;;;267.0;;34.069584747;;
Open;Dividends;HKD;2024-09-26;386;386;;;318.6;;40.6538191026;;
Open;Dividends;HKD;2024-09-27;1883;1883;;;600.0;;76.5608646;;
Open;Dividends;HKD;2024-09-27;2828;2828;;;21.85;;2.7880914858500003;;
Open;Dividends;HKD;2024-09-27;2828;2828;;;358.15;;45.70045609415;;
Open;Dividends;HKD;2024-09-27;5;5;;;1869.78;;238.58662235298002;;
Open;Dividends;HKD;2024-10-09;1972;1972;;;1904.0;;242.953143664;;
Open;Dividends;HKD;2024-10-10;2888;2888;;;89.69;;11.44457324329;;
Open;Dividends;HKD;2024-10-18;2318;2318;;;510.24;;65.10735925584001;;
Open;Dividends;HKD;2024-10-25;27;27;;;500.0;;63.800720500000004;;
Open;Dividends;HKD;2024-10-28;857;857;;;480.66;;61.33290863106001;;
Open;Dividends;HKD;2024-11-21;16;16;;;12325.6;;1572.7643211896002;;
Open;Dividends;HKD;2024-11-21;16;16;;;274.4;;35.0138354104;;
Open;Dividends;HKD;2024-11-29;2800;2800;;;930.0;;118.66934013000001;;
Open;Dividends;HKD;2024-12-19;5;5;;;1865.55;;238.04686825755002;;
Open;Dividends;SGD;2024-02-29;HMN;HMN;;;0.31;;0.23812827072;;
Open;Dividends;SGD;2024-02-29;HMN;HMN;;;1.62;;1.2444122534400002;;
Open;Dividends;SGD;2024-02-29;HMN;HMN;;;0.17;;0.13058647104;;
Open;Dividends;SGD;2024-03-28;C38U;C38U;;;10.08;;7.74300957696;;
Open;Dividends;SGD;2024-04-19;D05;D05;;;108.0;;82.960816896;;
Open;Dividends;SGD;2024-05-08;BS6;BS6;;;455.0;;349.51084896;;
Open;Dividends;SGD;2024-05-10;9CI;9CI;;;144.0;;110.614422528;;
Open;Dividends;SGD;2024-05-14;F34;F34;;;880.0;;675.97702656;;
Open;Dividends;SGD;2024-05-20;D05;D05;;;118.8;;91.2568985856;;
Open;Dividends;SGD;2024-05-21;O39;O39;;;336.0;;258.100319232;;
Open;Dividends;SGD;2024-08-23;O39;O39;;;352.0;;270.390810624;;
Open;Dividends;SGD;2024-08-26;D05;D05;;;118.8;;91.2568985856;;
Open;Dividends;SGD;2024-08-29;F34;F34;;;540.0;;414.80408448;;
Open;Dividends;SGD;2024-08-29;HMN;HMN;;;1.03;;0.79120038336;;
Open;Dividends;SGD;2024-08-29;HMN;HMN;;;0.39;;0.29958072768;;
Open;Dividends;SGD;2024-08-29;HMN;HMN;;;0.32;;0.24580982784;;
Open;Dividends;SGD;2024-09-26;C38U;C38U;;;0.11;;0.08449712832;;
Open;Dividends;SGD;2024-09-26;C38U;C38U;;;0.09;;0.06913401408;;
Open;Dividends;SGD;2024-09-26;C38U;C38U;;;9.84;;7.55865220608;;
Open;Dividends;SGD;2024-10-17;C38U;C38U;;;3.83;;2.94203637696;;
Open;Dividends;SGD;2024-10-17;C38U;C38U;;;0.07;;0.053770899840000004;;
Open;Dividends;SGD;2024-10-17;C38U;C38U;;;0.09;;0.06913401408;;
Open;Dividends;SGD;2024-11-25;D05;D05;;;118.8;;91.2568985856;;
Open;Dividends;USD;2024-01-18;BABA;BABA;;;2600.0;;2600.0;;
Open;Dividends;USD;2024-02-01;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2024-03-14;MSFT;MSFT;;;150.0;;150.0;;
Open;Dividends;USD;2024-03-26;META;META;;;100.0;;100.0;;
Open;Dividends;USD;2024-03-27;IVV;IVV;;;166.53;;166.53;;
Open;Dividends;USD;2024-03-28;BHP;BHP;;;1726.46;;1726.46;;
Open;Dividends;USD;2024-03-28;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2024-04-04;SOUHY;SOUHY;;;6.0;;6.0;;
Open;Dividends;USD;2024-04-23;9618;9618;;;6.08;;6.08;;
Open;Dividends;USD;2024-04-23;9618;9618;;;1.14;;1.14;;
Open;Dividends;USD;2024-05-01;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2024-05-15;H78;H78;;;160.0;;160.0;;
Open;Dividends;USD;2024-06-13;MSFT;MSFT;;;150.0;;150.0;;
Open;Dividends;USD;2024-06-17;GOOG;GOOG;;;80.0;;80.0;;
Open;Dividends;USD;2024-06-17;IVV;IVV;;;161.11;;161.11;;
Open;Dividends;USD;2024-06-26;META;META;;;100.0;;100.0;;
Open;Dividends;USD;2024-06-28;NOV;NOV;;;22.5;;22.5;;
Open;Dividends;USD;2024-07-12;BABA;BABA;;;1518.0;;1518.0;;
Open;Dividends;USD;2024-07-12;BABA;BABA;;;2300.0;;2300.0;;
Open;Dividends;USD;2024-08-01;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2024-09-12;MSFT;MSFT;;;150.0;;150.0;;
Open;Dividends;USD;2024-09-16;GOOG;GOOG;;;80.0;;80.0;;
Open;Dividends;USD;2024-09-26;META;META;;;100.0;;100.0;;
Open;Dividends;USD;2024-09-27;NOV;NOV;;;22.5;;22.5;;
Open;Dividends;USD;2024-09-30;IVV;IVV;;;223.46;;223.46;;
Open;Dividends;USD;2024-10-03;BHP;BHP;;;497.28;;497.28;;
Open;Dividends;USD;2024-10-03;BHP;BHP;;;1276.87;;1276.87;;
Open;Dividends;USD;2024-10-16;H78;H78;;;60.0;;60.0;;
Open;Dividends;USD;2024-10-17;SOUHY;SOUHY;;;46.5;;46.5;;
Open;Dividends;USD;2024-11-01;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2024-12-12;MSFT;MSFT;;;166.0;;166.0;;
Open;Dividends;USD;2024-12-16;GOOG;GOOG;;;80.0;;80.0;;
Open;Dividends;USD;2024-12-20;IVV;IVV;;;213.42;;213.42;;
Open;Dividends;USD;2024-12-20;NOV;NOV;;;22.5;;22.5;;
Open;Dividends;USD;2024-12-27;META;META;;;100.0;;100.0;;
Open;Trades;HKD;2023-01-04;3690;3690.SPO;Stocks;0.0;0.0;-0.6;0.0;0.0;C
Open;Trades;HKD;2023-04-25;3918;3918;Stocks;6.1031;4.96487185;-0.8135;0.6335248024403358;0.0;C
Open;Trades;SGD;2023-04-27;HMN;HMN.BON;Stocks;0.0;0.0;-0.4156;0.0;0.0;C
Open;Trades;SGD;2023-08-09;HMN;HMNNR;Stocks;0.0;0.0;-0.972;0.0;0.0;C
Open;Trades;USD;2023-01-09;AMZN;AMZN;Stocks;88.55;17710.0;-200.0;17710.0;-1.434559;C
Open;Trades;USD;2023-01-03;GOOG;GOOG;Stocks;90.056;45028.0;-500.0;45028.0;-3.6036412;"C;P"
Open;Trades;USD;2023-01-03;GOOG;GOOG;Stocks;90.064;45032.0;-500.0;45032.0;-3.6037328;"C;P"
Open;Trades;USD;2023-02-24;GOOG;GOOG;Stocks;132.5;-53000.0;400.0;-53000.0;0.0;"A;O"
Open;Trades;USD;2023-01-04;MSFT;MSFT;Stocks;285.0;-85500.0;300.0;-85500.0;0.0;"A;O"
Open;Trades;USD;2023-01-05;MSFT;MSFT;Stocks;285.0;-57000.0;200.0;-57000.0;0.0;"A;O"
Open;Trades;USD;2023-01-06;MSFT;MSFT;Stocks;223.9875;89595.0;-400.0;89595.0;-4.1097255;"C;P"
Open;Trades;EUR;2023-12-15;MC;MC 15DEC23 720 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2023-01-09;AMZN;AMZN 21JUN24 127.5 P;Equity and Index Options;40.33;8066.0;-2.0;8066.0;-1.5708914;O
Open;Trades;USD;2023-09-15;GLD;GLD 15SEP23 156 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2023-01-03;GOOG;GOOG 21JUN24 105 P;Equity and Index Options;20.414;10207.0;-5.0;10207.0;-2.6566903;"O;P"
Open;Trades;USD;2023-01-03;GOOG;GOOG 21JUN24 110 P;Equity and Index Options;23.826;11913.0;-5.0;11913.0;-1.9157577;"O;P"
Open;Trades;USD;2023-02-24;GOOG;GOOG 21JUN24 132.5 P;Equity and Index Options;0.0;0.0;4.0;0.0;0.0;"A;C"
Open;Trades;USD;2023-01-04;MSFT;MSFT 17MAR23 285 P;Equity and Index Options;0.0;0.0;3.0;0.0;0.0;"A;C"
Open;Trades;USD;2023-01-05;MSFT;MSFT 17MAR23 285 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2023-06-16;MSFT;MSFT 16JUN23 285 P;Equity and Index Options;0.0;0.0;5.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2023-01-06;MSFT;MSFT 19JAN24 245 P;Equity and Index Options;34.8925;13957.0;-4.0;13957.0;-2.6969753;"O;P"
Open;Corporate Actions;HKD;2023-01-05;3690;3690.SPO;Stocks;;0.0;60.6;0.0;;
Open;Corporate Actions;HKD;2023-03-24;3690;3690;Stocks;;0.0;60.0;0.0;;
Open;Corporate Actions;HKD;2023-03-24;3690;3690.SPO;Stocks;;0.0;-60.0;0.0;;
Open;Corporate Actions;HKD;2023-05-16;3918;3918;Stocks;;0.0;18.8135;0.0;;
Open;Corporate Actions;SGD;2023-04-28;HMN;HMN.BON;Stocks;;0.0;68.4156;0.0;;
Open;Corporate Actions;SGD;2023-05-15;HMN;HMN;Stocks;;0.0;68.0;0.0;;
Open;Corporate Actions;SGD;2023-05-15;HMN;HMN.BON;Stocks;;0.0;-68.0;0.0;;
Open;Corporate Actions;SGD;2023-08-10;HMN;HMN;Stocks;;0.0;1.972;0.0;;
Open;Corporate Actions;SGD;2023-09-06;HMN;HMNNRO;Stocks;;0.0;-1.0;0.0;;
Open;Corporate Actions;USD;2023-08-22;CPRT;CPRT;Stocks;;0.0;400.0;0.0;;
Open;Withholding Tax;HKD;2023-06-30;386;386;;;-43.34;;-5.530246452940001;;
Open;Withholding Tax;HKD;2023-07-10;2318;2318;;;-85.01;;-10.847398499410001;;
Open;Withholding Tax;HKD;2023-08-04;939;939;;;-168.79;;-21.53784722639;;
Open;Withholding Tax;HKD;2023-08-10;390;390;;;-217.64;;-27.77117761924;;
Open;Withholding Tax;HKD;2023-08-18;1398;1398;;;-197.54;;-25.20638865514;;
Open;Withholding Tax;HKD;2023-09-28;386;386;;;-31.56;;-4.0271014779600005;;
Open;Withholding Tax;HKD;2023-10-25;2318;2318;;;-49.86;;-6.362207848260001;;
Open;Withholding Tax;HKD;2023-10-25;2318;2318;;;49.86;;6.362207848260001;;
Open;Withholding Tax;HKD;2023-10-25;2318;2318;;;-49.86;;-6.362207848260001;;
Open;Withholding Tax;HKD;2023-10-30;857;857;;;-0.87;;-0.11101325367;;
Open;Withholding Tax;USD;2023-02-01;FCX;FCX;;;-1.85;;-1.85;;
Open;Withholding Tax;USD;2023-02-01;FCX;FCX;;;-20.66;;-20.66;;
Open;Withholding Tax;USD;2023-03-09;MSFT;MSFT;;;-40.8;;-40.8;;
Open;Withholding Tax;USD;2023-03-29;IVV;IVV;;;-12.86;;-12.86;;
Open;Withholding Tax;USD;2023-03-29;IVV;IVV;;;-36.59;;-36.59;;
Open;Withholding Tax;USD;2023-03-31;NOV;NOV;;;-1.58;;-1.58;;
Open;Withholding Tax;USD;2023-03-31;NOV;NOV;;;-2.93;;-2.93;;
Open;Withholding Tax;USD;2023-05-01;FCX;FCX;;;-11.25;;-11.25;;
Open;Withholding Tax;USD;2023-05-01;FCX;FCX;;;-11.25;;-11.25;;
Open;Withholding Tax;USD;2023-06-08;MSFT;MSFT;;;-40.8;;-40.8;;
Open;Withholding Tax;USD;2023-06-13;IVV;IVV;;;-20.08;;-20.08;;
Open;Withholding Tax;USD;2023-06-13;IVV;IVV;;;-20.08;;-20.08;;
Open;Withholding Tax;USD;2023-06-30;NOV;NOV;;;-4.5;;-4.5;;
Open;Withholding Tax;USD;2023-08-01;FCX;FCX;;;-11.25;;-11.25;;
Open;Withholding Tax;USD;2023-08-01;FCX;FCX;;;-11.25;;-11.25;;
Open;Withholding Tax;USD;2023-09-14;MSFT;MSFT;;;-40.8;;-40.8;;
Open;Withholding Tax;USD;2023-09-29;NOV;NOV;;;-4.5;;-4.5;;
Open;Withholding Tax;USD;2023-10-02;IVV;IVV;;;-59.61;;-59.61;;
Open;Withholding Tax;USD;2023-11-01;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2023-12-14;MSFT;MSFT;;;-45.0;;-45.0;;
Open;Withholding Tax;USD;2023-12-22;NOV;NOV;;;-0.44;;-0.44;;
Open;Withholding Tax;USD;2023-12-22;NOV;NOV;;;-4.07;;-4.07;;
Open;Withholding Tax;USD;2023-12-27;IVV;IVV;;;-57.76;;-57.76;;
Open;Dividends;CNH;2023-07-31;3188;3188;;;430.0;;64.05007207999999;;
Open;Dividends;HKD;2023-03-16;16;16;;;5571.25;;710.89952817125;;
Open;Dividends;HKD;2023-03-16;16;16;;;53.75;;6.858577453750001;;
Open;Dividends;HKD;2023-03-20;14;14;;;38.61;;4.92669163701;;
Open;Dividends;HKD;2023-03-20;14;14;;;1131.39;;144.36699433299003;;
Open;Dividends;HKD;2023-04-11;808;808;;;1500.0;;191.4021615;;
Open;Dividends;HKD;2023-04-27;5;5;;;4330.56;;552.58569633696;;
Open;Dividends;HKD;2023-05-04;1972;1972;;;3394.56;;433.15074756096004;;
Open;Dividends;HKD;2023-05-04;1972;1972;;;413.44;;52.755539767040005;;
Open;Dividends;HKD;2023-05-11;2888;2888;;;1.1;;0.14036158510000002;;
Open;Dividends;HKD;2023-05-11;2888;2888;;;139.46;;17.795296961860004;;
Open;Dividends;HKD;2023-05-29;215;215;;;2605.0;;332.401753805;;
Open;Dividends;HKD;2023-05-31;2800;2800;;;150.0;;19.14021615;;
Open;Dividends;HKD;2023-06-05;700;700;;;1454.4;;185.58353579040002;;
Open;Dividends;HKD;2023-06-14;1883;1883;;;1850.0;;236.06266585000003;;
Open;Dividends;HKD;2023-06-23;5;5;;;1879.72;;239.85498067652003;;
Open;Dividends;HKD;2023-06-30;386;386;;;433.4;;55.3024645294;;
Open;Dividends;HKD;2023-07-10;2318;2318;;;850.13;;108.47781303733001;;
Open;Dividends;HKD;2023-07-18;66;66;;;445.0;;56.78264124500001;;
Open;Dividends;HKD;2023-07-28;2828;2828;;;80.0;;10.208115280000001;;
Open;Dividends;HKD;2023-07-28;857;857;;;485.54;;61.95560366314001;;
Open;Dividends;HKD;2023-08-04;939;939;;;1687.94;;215.38357632154003;;
Open;Dividends;HKD;2023-08-10;390;390;;;2176.4;;277.7117761924;;
Open;Dividends;HKD;2023-08-18;1398;1398;;;1975.41;;252.06516256581003;;
Open;Dividends;HKD;2023-09-04;215;215;;;1140.0;;145.46564274000002;;
Open;Dividends;HKD;2023-09-05;14;14;;;270.0;;34.45238907;;
Open;Dividends;HKD;2023-09-14;808;808;;;1490.0;;190.12614709000002;;
Open;Dividends;HKD;2023-09-21;5;5;;;1879.68;;239.84987661888002;;
Open;Dividends;HKD;2023-09-28;2828;2828;;;568.0;;72.477618488;;
Open;Dividends;HKD;2023-09-28;386;386;;;315.6;;40.27101477960001;;
Open;Dividends;HKD;2023-09-29;1883;1883;;;600.0;;76.5608646;;
Open;Dividends;HKD;2023-10-12;1972;1972;;;645.48;;82.36417813668001;;
Open;Dividends;HKD;2023-10-12;1972;1972;;;1202.52;;153.44328483132;;
Open;Dividends;HKD;2023-10-13;2888;2888;;;60.04;;7.661190517640001;;
Open;Dividends;HKD;2023-10-13;66;66;;;210.0;;26.79630261;;
Open;Dividends;HKD;2023-10-25;2318;2318;;;505.93;;64.55739704513;;
Open;Dividends;HKD;2023-10-27;27;27;;;200.0;;25.520288200000003;;
Open;Dividends;HKD;2023-10-30;857;857;;;8.7;;1.1101325367;;
Open;Dividends;HKD;2023-10-30;857;857;;;449.44;;57.34919164304;;
Open;Dividends;HKD;2023-11-16;16;16;;;16650.0;;2124.5639926500003;;
Open;Dividends;HKD;2023-11-30;2800;2800;;;825.0;;105.27118882500001;;
Open;Dividends;HKD;2023-12-21;5;5;;;1872.67;;238.95539051747002;;
Open;Dividends;SGD;2023-03-17;C38U;C38U;;;0.13;;0.09986024256;;
Open;Dividends;SGD;2023-03-17;C38U;C38U;;;0.2;;0.1536311424;;
Open;Dividends;SGD;2023-03-17;C38U;C38U;;;9.58;;7.35893172096;;
Open;Dividends;SGD;2023-04-21;D05;D05;;;84.0;;64.525079808;;
Open;Dividends;SGD;2023-04-21;D05;D05;;;100.0;;76.8155712;;
Open;Dividends;SGD;2023-05-10;9CI;9CI;;;144.0;;110.614422528;;
Open;Dividends;SGD;2023-05-12;F34;F34;;;880.0;;675.97702656;;
Open;Dividends;SGD;2023-05-19;O39;O39;;;320.0;;245.80982784;;
Open;Dividends;SGD;2023-05-22;D05;D05;;;84.0;;64.525079808;;
Open;Dividends;SGD;2023-05-25;BS6;BS6;;;350.0;;268.8544992;;
Open;Dividends;SGD;2023-08-24;D05;D05;;;96.0;;73.742948352;;
Open;Dividends;SGD;2023-08-25;O39;O39;;;320.0;;245.80982784;;
Open;Dividends;SGD;2023-08-29;HMN;HMN;;;1.11;;0.8526528403200001;;
Open;Dividends;SGD;2023-08-29;HMN;HMN;;;0.5;;0.384077856;;
Open;Dividends;SGD;2023-08-29;HMN;HMN;;;0.28;;0.21508359936000002;;
Open;Dividends;SGD;2023-08-30;F34;F34;;;480.0;;368.71474176;;
Open;Dividends;SGD;2023-09-15;C38U;C38U;;;0.04;;0.03072622848;;
Open;Dividends;SGD;2023-09-15;C38U;C38U;;;0.44;;0.33798851328;;
Open;Dividends;SGD;2023-09-15;C38U;C38U;;;9.32;;7.15921123584;;
Open;Dividends;SGD;2023-10-11;HMN;HMN;;;0.3;;0.2304467136;;
Open;Dividends;SGD;2023-10-11;HMN;HMN;;;0.08;;0.06145245696;;
Open;Dividends;SGD;2023-10-11;HMN;HMN;;;0.1;;0.0768155712;;
Open;Dividends;SGD;2023-11-27;D05;D05;;;96.0;;73.742948352;;
Open;Dividends;USD;2023-02-01;FCX;FCX;;;6.15;;6.15;;
Open;Dividends;USD;2023-02-01;FCX;FCX;;;68.85;;68.85;;
Open;Dividends;USD;2023-03-09;MSFT;MSFT;;;136.0;;136.0;;
Open;Dividends;USD;2023-03-29;IVV;IVV;;;42.85;;42.85;;
Open;Dividends;USD;2023-03-29;IVV;IVV;;;121.95;;121.95;;
Open;Dividends;USD;2023-03-30;BHP;BHP;;;2142.32;;2142.32;;
Open;Dividends;USD;2023-03-31;NOV;NOV;;;5.25;;5.25;;
Open;Dividends;USD;2023-03-31;NOV;NOV;;;9.75;;9.75;;
Open;Dividends;USD;2023-04-06;SOUHY;SOUHY;;;64.5;;64.5;;
Open;Dividends;USD;2023-04-27;9618;9618;;;5.89;;5.89;;
Open;Dividends;USD;2023-05-01;FCX;FCX;;;37.5;;37.5;;
Open;Dividends;USD;2023-05-01;FCX;FCX;;;37.5;;37.5;;
Open;Dividends;USD;2023-05-10;H78;H78;;;160.0;;160.0;;
Open;Dividends;USD;2023-06-08;MSFT;MSFT;;;136.0;;136.0;;
Open;Dividends;USD;2023-06-13;IVV;IVV;;;66.93;;66.93;;
Open;Dividends;USD;2023-06-13;IVV;IVV;;;66.93;;66.93;;
Open;Dividends;USD;2023-06-30;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2023-08-01;FCX;FCX;;;37.5;;37.5;;
Open;Dividends;USD;2023-08-01;FCX;FCX;;;37.5;;37.5;;
Open;Dividends;USD;2023-09-14;MSFT;MSFT;;;136.0;;136.0;;
Open;Dividends;USD;2023-09-28;BHP;BHP;;;1911.89;;1911.89;;
Open;Dividends;USD;2023-09-29;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2023-10-02;IVV;IVV;;;198.7;;198.7;;
Open;Dividends;USD;2023-10-11;H78;H78;;;60.0;;60.0;;
Open;Dividends;USD;2023-10-12;SOUHY;SOUHY;;;48.0;;48.0;;
Open;Dividends;USD;2023-11-01;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2023-12-14;MSFT;MSFT;;;150.0;;150.0;;
Open;Dividends;USD;2023-12-22;NOV;NOV;;;1.45;;1.45;;
Open;Dividends;USD;2023-12-22;NOV;NOV;;;13.55;;13.55;;
Open;Dividends;USD;2023-12-27;IVV;IVV;;;192.53;;192.53;;
Open;Trades;HKD;2022-10-31;16;16;Stocks;85.0;-255000.0;3000.0;-32538.367455000003;-543.2675;"O;P"
Open;Trades;HKD;2022-01-18;200;200;Stocks;9.2;-18400.0;2000.0;-2347.8665144;-42.5244;O
Open;Trades;HKD;2022-10-31;2800;2800;Stocks;24.0;-24000.0;1000.0;-3062.434584;-23.584;"A;O"
Open;Trades;HKD;2022-09-13;3918;3918;Stocks;6.0527;5.74280176;-0.9488;0.7327897799533362;0.0;C
Open;Trades;HKD;2022-06-29;700;700;Stocks;485.3;-99971.8;206.0;-12756.5457393638;-220.3252263;"A;O"
Open;Trades;HKD;2022-01-19;9618;9618.SPO;Stocks;0.0;0.0;-0.0476;0.0;0.0;O
Open;Trades;HKD;2022-01-19;9618;9618.SPO;Stocks;0.0;0.0;0.0476;0.0;0.0;Ca
Open;Trades;HKD;2022-01-19;9618;9618.SPO;Stocks;221.0;10.5196;-0.0476;1.3423161187436001;0.0;C
Open;Trades;USD;2022-01-21;AMZN;AMZN;Stocks;3300.0;-330000.0;100.0;-330000.0;0.0;"A;O"
Open;Trades;USD;2022-03-17;AMZN;AMZN;Stocks;3090.0;154500.0;-50.0;154500.0;-1.79445;C
Open;Trades;USD;2022-07-15;AMZN;AMZN;Stocks;115.095;23019.0;-200.0;23019.0;-1.5531351;"C;P"
Open;Trades;USD;2022-10-27;AMZN;AMZN;Stocks;165.0;-132000.0;800.0;-132000.0;0.0;"A;O"
Open;Trades;USD;2022-10-28;AMZN;AMZN;Stocks;100.70125;80561.0;-800.0;80561.0;-5.9488469;"C;P"
Open;Trades;USD;2022-10-28;AMZN;AMZN;Stocks;165.0;-198000.0;1200.0;-198000.0;0.0;"A;O"
Open;Trades;USD;2022-10-31;AMZN;AMZN;Stocks;101.9;50950.0;-500.0;50950.0;-3.731755;C
Open;Trades;USD;2022-10-31;AMZN;AMZN;Stocks;102.2;51100.0;-500.0;51100.0;-3.73519;"C;P"
Open;Trades;USD;2022-10-31;AMZN;AMZN;Stocks;102.35;51175.0;-500.0;51175.0;-3.7369075;C
Open;Trades;USD;2022-10-31;AMZN;AMZN;Stocks;102.6;51300.0;-500.0;51300.0;-3.73977;"C;P"
Open;Trades;USD;2022-11-01;AMZN;AMZN;Stocks;145.0;-174000.0;1200.0;-174000.0;0.0;"A;O"
Open;Trades;USD;2022-11-02;AMZN;AMZN;Stocks;145.0;-116000.0;800.0;-116000.0;0.0;"A;O"
Open;Trades;USD;2022-11-04;AMZN;AMZN;Stocks;91.5;45750.0;-500.0;45750.0;-3.612675;"C;P"
Open;Trades;USD;2022-11-04;AMZN;AMZN;Stocks;91.8;45900.0;-500.0;45900.0;-3.61611;C
Open;Trades;USD;2022-11-10;AMZN;AMZN;Stocks;96.0;38400.0;-400.0;38400.0;-2.93136;C
Open;Trades;USD;2022-12-28;AMZN;AMZN;Stocks;130.0;-26000.0;200.0;-26000.0;0.0;"A;O"
Open;Trades;USD;2022-01-21;BABA;BABA;Stocks;250.0;-50000.0;200.0;-50000.0;0.0;"A;O"
Open;Trades;USD;2022-01-21;BABA;BABA;Stocks;240.0;-96000.0;400.0;-96000.0;0.0;"A;O"
Open;Trades;USD;2022-01-21;BABA;BABA;Stocks;220.0;-44000.0;200.0;-44000.0;0.0;"A;O"
Open;Trades;USD;2022-03-02;BABA;BABA;Stocks;180.0;-72000.0;400.0;-72000.0;0.0;"A;O"
Open;Trades;USD;2022-03-18;BABA;BABA;Stocks;180.0;-72000.0;400.0;-72000.0;0.0;"A;O"
Open;Trades;USD;2022-06-17;BABA;BABA;Stocks;100.0;10000.0;-100.0;10000.0;-0.242;"A;C"
Open;Trades;USD;2022-06-17;BABA;BABA;Stocks;240.0;-48000.0;200.0;-48000.0;0.0;"A;O"
Open;Trades;USD;2022-07-08;BABA;BABA;Stocks;100.0;10000.0;-100.0;10000.0;-0.242;"A;C"
Open;Trades;USD;2022-08-10;BABA;BABA;Stocks;150.0;-15000.0;100.0;-15000.0;0.0;"A;O"
Open;Trades;USD;2022-08-10;BABA;BABA;Stocks;165.0;-16500.0;100.0;-16500.0;0.0;"A;O"
Open;Trades;USD;2022-09-21;BABA;BABA;Stocks;175.0;-35000.0;200.0;-35000.0;0.0;"A;O"
Open;Trades;USD;2022-09-21;BABA;BABA;Stocks;160.0;-32000.0;200.0;-32000.0;0.0;"A;O"
Open;Trades;USD;2022-09-21;BABA;BABA;Stocks;150.0;-15000.0;100.0;-15000.0;0.0;"A;O"
Open;Trades;USD;2022-10-24;BABA;BABA;Stocks;150.0;-15000.0;100.0;-15000.0;0.0;"A;O"
Open;Trades;USD;2022-01-12;FCX;FCX;Stocks;40.0;20000.0;-500.0;20000.0;-0.167;"A;C"
Open;Trades;USD;2022-09-22;GLD;GLD;Stocks;155.73;31146.0;-200.0;31146.0;-1.7392434;"C;P"
Open;Trades;USD;2022-10-26;GOOG;GOOG;Stocks;132.5;-265000.0;2000.0;-265000.0;0.0;"A;O"
Open;Trades;USD;2022-10-27;GOOG;GOOG;Stocks;93.91;46955.0;-500.0;46955.0;-3.6402695;"C;P"
Open;Trades;USD;2022-10-27;GOOG;GOOG;Stocks;93.988;46994.0;-500.0;46994.0;-3.6411626;"C;P"
Open;Trades;USD;2022-10-28;GOOG;GOOG;Stocks;96.655;38662.0;-400.0;38662.0;-2.9373598;"C;P"
Open;Trades;USD;2022-12-21;GOOG;GOOG;Stocks;132.5;-119250.0;900.0;-119250.0;0.0;"A;O"
Open;Trades;USD;2022-12-29;GOOG;GOOG;Stocks;89.06;44530.0;-500.0;44530.0;-3.584737;"C;P"
Open;Trades;USD;2022-07-13;IVV;IVV;Stocks;440.0;-44000.0;100.0;-44000.0;0.0;"A;O"
Open;Trades;USD;2022-06-14;META;META;Stocks;325.0;-65000.0;200.0;-65000.0;0.0;"A;O"
Open;Trades;USD;2022-07-27;META;META;Stocks;310.0;-31000.0;100.0;-31000.0;0.0;"A;O"
Open;Trades;USD;2022-10-06;META;META;Stocks;230.0;-23000.0;100.0;-23000.0;0.0;"A;O"
Open;Trades;USD;2022-11-07;META;META;Stocks;96.5;19300.0;-200.0;19300.0;-1.46797;"C;P"
Open;Trades;EUR;2022-10-24;MC;MC 16DEC22 720 P;Equity and Index Options;87.32;-8732.0;1.0;-9476.401052764;-1.1;C
Open;Trades;EUR;2022-10-24;MC;MC 15DEC23 720 P;Equity and Index Options;124.72;12472.0;-1.0;13535.235218744001;-1.1;O
Open;Trades;EUR;2022-01-21;MC;MC 16DEC22 720.0 P;Equity and Index Options;94.1;9410.0;-1.0;10212.20040157;-1.1;O
Open;Trades;HKD;2022-06-29;700;700 29JUN22 485.3 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;HKD;2022-10-31;2800;2800 29DEC22 24 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-01-21;AMZN;AMZN 21JAN22 3300.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-01-25;AMZN;AMZN 18MAR22 2820.0 C;Equity and Index Options;180.02;-18002.0;1.0;-18002.0;-0.69135;O
Open;Trades;USD;2022-03-17;AMZN;AMZN 18MAR22 2820.0 C;Equity and Index Options;264.13;26413.0;-1.0;26413.0;-0.8360363;C
Open;Trades;USD;2022-01-25;AMZN;AMZN 18MAR22 2960.0 C;Equity and Index Options;113.11;22622.0;-2.0;22622.0;-0.8024322;O
Open;Trades;USD;2022-03-17;AMZN;AMZN 18MAR22 2960.0 C;Equity and Index Options;126.64;-25328.0;2.0;-25328.0;-0.6983;C
Open;Trades;USD;2022-11-01;AMZN;AMZN 17MAR23 145 P;Equity and Index Options;0.0;0.0;12.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-11-02;AMZN;AMZN 17MAR23 145 P;Equity and Index Options;0.0;0.0;8.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-10-27;AMZN;AMZN 17MAR23 165 P;Equity and Index Options;0.0;0.0;8.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-10-28;AMZN;AMZN 17MAR23 165 P;Equity and Index Options;0.0;0.0;12.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-01-21;AMZN;AMZN 17MAR23 2900.0 P;Equity and Index Options;362.5;36250.0;-1.0;36250.0;-0.928405;O
Open;Trades;USD;2022-01-10;AMZN;AMZN 17MAR23 3300.0 P;Equity and Index Options;460.0;46000.0;-1.0;46000.0;-0.97795;O
Open;Trades;USD;2022-07-15;AMZN;AMZN 16JUN23 130 P;Equity and Index Options;23.985;4797.0;-2.0;4797.0;-1.5125113;"O;P"
Open;Trades;USD;2022-12-28;AMZN;AMZN 16JUN23 130 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-10-28;AMZN;AMZN 19JAN24 132.5 P;Equity and Index Options;35.51875;28415.0;-8.0;28415.0;-5.2613435;"O;P"
Open;Trades;USD;2022-11-04;AMZN;AMZN 21JUN24 90 P;Equity and Index Options;15.45;15450.0;-10.0;15450.0;-3.057105;O
Open;Trades;USD;2022-01-21;BABA;BABA 21JAN22 220.0 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-01-21;BABA;BABA 21JAN22 240.0 P;Equity and Index Options;0.0;0.0;4.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-01-21;BABA;BABA 21JAN22 250.0 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-03-02;BABA;BABA 18MAR22 180.0 P;Equity and Index Options;0.0;0.0;4.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-03-16;BABA;BABA 18MAR22 180.0 P;Equity and Index Options;77.76;-15552.0;2.0;-15552.0;-0.6983;C
Open;Trades;USD;2022-03-18;BABA;BABA 18MAR22 180.0 P;Equity and Index Options;0.0;0.0;4.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-03-23;BABA;BABA 29APR22 100.0 C;Equity and Index Options;22.46;2246.0;-1.0;2246.0;-0.7127846;O
Open;Trades;USD;2022-04-29;BABA;BABA 29APR22 100.0 C;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2022-04-21;BABA;BABA 17JUN22 100.0 C;Equity and Index Options;4.16;416.0;-1.0;416.0;-0.7034516;O
Open;Trades;USD;2022-06-17;BABA;BABA 17JUN22 100 C;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-06-17;BABA;BABA 17JUN22 240 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-07-05;BABA;BABA 08JUL22 100 C;Equity and Index Options;19.68;1968.0;-1.0;1968.0;-0.7463972;O
Open;Trades;USD;2022-07-08;BABA;BABA 08JUL22 100 C;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-08-10;BABA;BABA 16SEP22 150 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-08-10;BABA;BABA 16SEP22 165 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-09-21;BABA;BABA 16DEC22 150 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-03-23;BABA;BABA 17MAR23 160.0 P;Equity and Index Options;50.54;5054.0;-1.0;5054.0;-0.7271054;O
Open;Trades;USD;2022-04-21;BABA;BABA 17MAR23 160.0 P;Equity and Index Options;74.34;7434.0;-1.0;7434.0;-0.7392434;O
Open;Trades;USD;2022-09-21;BABA;BABA 17MAR23 160 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-07-05;BABA;BABA 16JUN23 150 P;Equity and Index Options;43.12;4312.0;-1.0;4312.0;-0.8000748;O
Open;Trades;USD;2022-10-24;BABA;BABA 16JUN23 150 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-03-16;BABA;BABA 16JUN23 175.0 P;Equity and Index Options;77.96;15592.0;-2.0;15592.0;-0.7821792;O
Open;Trades;USD;2022-09-21;BABA;BABA 16JUN23 175 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-01-21;CPRT;CPRT 21JAN22 115.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2022-02-04;META;FB 17MAR23 230.0 P;Equity and Index Options;33.8;3380.0;-1.0;3380.0;-0.770568;O
Open;Trades;USD;2022-01-21;META;FB 17MAR23 310.0 P;Equity and Index Options;46.0;4600.0;-1.0;4600.0;-1.05699;O
Open;Trades;USD;2022-01-12;FCX;FCX 21JAN22 40.0 C;Equity and Index Options;0.0;0.0;5.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-01-21;FCX;FCX 21JAN22 42.0 C;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2022-09-22;GLD;GLD 15SEP23 156 P;Equity and Index Options;8.57;1714.0;-2.0;1714.0;-1.4419106;"O;P"
Open;Trades;USD;2022-10-26;GOOG;GOOG 17MAR23 132.5 P;Equity and Index Options;0.0;0.0;20.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-01-21;GOOG;GOOG 17MAR23 2650.0 P;Equity and Index Options;312.0;31200.0;-1.0;31200.0;-1.20265;O
Open;Trades;USD;2022-10-27;GOOG;GOOG 19JAN24 132.5 P;Equity and Index Options;39.072;19536.0;-5.0;19536.0;-2.7840244;"O;P"
Open;Trades;USD;2022-10-28;GOOG;GOOG 19JAN24 132.5 P;Equity and Index Options;36.675;14670.0;-4.0;14670.0;-1.581263;"O;P"
Open;Trades;USD;2022-12-21;GOOG;GOOG 19JAN24 132.5 P;Equity and Index Options;0.0;0.0;9.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-12-29;GOOG;GOOG 21JUN24 115 P;Equity and Index Options;28.35;14175.0;-5.0;14175.0;-3.0012575;"O;P"
Open;Trades;USD;2022-10-27;GOOG;GOOG 21JUN24 132.5 P;Equity and Index Options;39.398;19699.0;-5.0;19699.0;-3.1777571;"O;P"
Open;Trades;USD;2022-03-08;IVV;IVV 18MAR22 445.0 P;Equity and Index Options;20.25;-2025.0;1.0;-2025.0;-0.64915;C
Open;Trades;USD;2022-03-08;IVV;IVV 16SEP22 440.0 P;Equity and Index Options;37.35;3735.0;-1.0;3735.0;-0.6703785;O
Open;Trades;USD;2022-07-13;IVV;IVV 16SEP22 440 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-06-14;META;META 20JAN23 325 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-10-06;META;META 17MAR23 230 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-07-27;META;META 17MAR23 310 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2022-01-21;MSFT;MSFT 21JAN22 215.0 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2022-01-24;MSFT;MSFT 17MAR23 285.0 P;Equity and Index Options;38.55;19275.0;-5.0;19275.0;-3.5159525;O
Open;Trades;USD;2022-01-24;MSFT;MSFT 16JUN23 285.0 P;Equity and Index Options;42.45;21225.0;-5.0;21225.0;-3.5258975;O
Open;Corporate Actions;HKD;2022-01-20;9618;9618.SPO;Stocks;;0.0;19.0476;0.0;;
Open;Corporate Actions;HKD;2022-03-28;9618;9618;Stocks;;0.0;19.0;0.0;;
Open;Corporate Actions;HKD;2022-03-28;9618;9618.SPO;Stocks;;0.0;-19.0;0.0;;
Open;Corporate Actions;HKD;2022-09-29;3918;3918;Stocks;;0.0;18.9488;0.0;;
Open;Corporate Actions;SGD;2022-04-22;BS6;BS6.SPO;Stocks;;0.0;7000.0;0.0;;
Open;Corporate Actions;SGD;2022-04-28;BS6;BS6.SPO;Stocks;;0.0;-7000.0;0.0;;
Open;Corporate Actions;USD;2022-06-06;AMZN;AMZN;Stocks;;0.0;950.0;0.0;;
Open;Corporate Actions;USD;2022-11-04;CPRT;CPRT;Stocks;;0.0;200.0;0.0;;
Open;Corporate Actions;USD;2022-06-06;AMZN;AMZN;Equity and Index Options;;0.0;-19.0;0.0;;
Open;Corporate Actions;USD;2022-06-06;AMZN;AMZN;Equity and Index Options;;0.0;-19.0;0.0;;
Open;Corporate Actions;USD;2022-07-18;GOOG;GOOG;Equity and Index Options;;0.0;-19.0;0.0;;
Open;Transaction Fees;HKD;2022-01-18;200;200;Stocks;9.2;-24.5244;0.0;-3.1293487796604;;
Open;Transaction Fees;HKD;2022-06-29;700;700;Stocks;485.3;-132.8491963;0.0;-16.951748883571867;;
Open;Transaction Fees;HKD;2022-10-31;16;16;Stocks;85.0;-225.845;0.0;-28.818147442645003;;
Open;Transaction Fees;HKD;2022-10-31;16;16;Stocks;85.0;-113.4225;0.0;-14.472874441822501;;
Open;Transaction Fees;HKD;2022-10-31;2800;2800;Stocks;24.0;-0.684;0.0;-0.08727938564400001;;
Open;Withholding Tax;HKD;2022-06-20;2318;2318;;;-90.17;;-11.505821934970001;;
Open;Withholding Tax;HKD;2022-06-23;386;386;;;-72.32;;-9.228136213119999;;
Open;Withholding Tax;HKD;2022-07-27;1398;1398;;;-205.93;;-26.27696474513;;
Open;Withholding Tax;HKD;2022-07-29;857;857;;;-22.62;;-2.88634459542;;
Open;Withholding Tax;HKD;2022-07-29;939;939;;;-170.38;;-21.74073351758;;
Open;Withholding Tax;HKD;2022-08-09;390;390;;;-229.56;;-29.292186795960003;;
Open;Withholding Tax;HKD;2022-09-29;386;386;;;-37.02;;-4.723805345820001;;
Open;Withholding Tax;HKD;2022-10-20;2318;2318;;;-42.38;;-5.40774906958;;
Open;Withholding Tax;HKD;2022-10-28;857;857;;;-46.68;;-5.956435265880001;;
Open;Withholding Tax;USD;2022-02-01;FCX;FCX;;;-11.25;;-11.25;;
Open;Withholding Tax;USD;2022-02-01;FCX;FCX;;;-11.25;;-11.25;;
Open;Withholding Tax;USD;2022-03-10;MSFT;MSFT;;;-18.6;;-18.6;;
Open;Withholding Tax;USD;2022-03-25;NOV;NOV;;;-4.5;;-4.5;;
Open;Withholding Tax;USD;2022-05-02;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2022-06-09;MSFT;MSFT;;;-18.23;;-18.23;;
Open;Withholding Tax;USD;2022-06-09;MSFT;MSFT;;;-0.37;;-0.37;;
Open;Withholding Tax;USD;2022-06-24;NOV;NOV;;;-4.5;;-4.5;;
Open;Withholding Tax;USD;2022-08-01;FCX;FCX;;;-1.49;;-1.49;;
Open;Withholding Tax;USD;2022-08-01;FCX;FCX;;;-21.01;;-21.01;;
Open;Withholding Tax;USD;2022-09-08;MSFT;MSFT;;;-18.6;;-18.6;;
Open;Withholding Tax;USD;2022-09-30;IVV;IVV;;;-57.18;;-57.18;;
Open;Withholding Tax;USD;2022-09-30;NOV;NOV;;;-4.5;;-4.5;;
Open;Withholding Tax;USD;2022-11-01;FCX;FCX;;;-0.9;;-0.9;;
Open;Withholding Tax;USD;2022-11-01;FCX;FCX;;;-21.6;;-21.6;;
Open;Withholding Tax;USD;2022-12-08;MSFT;MSFT;;;-20.4;;-20.4;;
Open;Withholding Tax;USD;2022-12-19;IVV;IVV;;;-51.71;;-51.71;;
Open;Withholding Tax;USD;2022-12-23;NOV;NOV;;;-4.5;;-4.5;;
Open;Dividends;HKD;2022-03-17;16;16;;;1875.0;;239.252701875;;
Open;Dividends;HKD;2022-03-25;14;14;;;1170.0;;149.29368597;;
Open;Dividends;HKD;2022-04-11;808;808;;;1724.0;;219.984884284;;
Open;Dividends;HKD;2022-04-28;5;5;;;3388.17;;432.33537435297006;;
Open;Dividends;HKD;2022-04-29;27;27;;;300.0;;38.2804323;;
Open;Dividends;HKD;2022-05-05;1972;1972;;;3584.0;;457.323564544;;
Open;Dividends;HKD;2022-05-12;2888;2888;;;90.34;;11.52751417994;;
Open;Dividends;HKD;2022-06-06;700;700;;;640.0;;81.66492224000001;;
Open;Dividends;HKD;2022-06-20;2318;2318;;;901.7;;115.05821934970001;;
Open;Dividends;HKD;2022-06-23;386;386;;;723.2;;92.28136213120001;;
Open;Dividends;HKD;2022-07-19;66;66;;;510.0;;65.07673491;;
Open;Dividends;HKD;2022-07-27;1398;1398;;;2059.31;;262.77092346571004;;
Open;Dividends;HKD;2022-07-29;857;857;;;226.22;;28.86599798302;;
Open;Dividends;HKD;2022-07-29;939;939;;;1703.8;;217.4073351758;;
Open;Dividends;HKD;2022-08-09;390;390;;;2295.6;;292.92186795960004;;
Open;Dividends;HKD;2022-09-08;808;808;;;1750.0;;223.30252175;;
Open;Dividends;HKD;2022-09-16;14;14;;;270.0;;34.45238907;;
Open;Dividends;HKD;2022-09-29;386;386;;;370.2;;47.2380534582;;
Open;Dividends;HKD;2022-09-29;5;5;;;1695.13;;216.30103068233004;;
Open;Dividends;HKD;2022-10-06;1972;1972;;;1755.52;;224.00688170432002;;
Open;Dividends;HKD;2022-10-06;1972;1972;;;36.48;;4.65490056768;;
Open;Dividends;HKD;2022-10-14;2888;2888;;;40.18;;5.12702589938;;
Open;Dividends;HKD;2022-10-14;66;66;;;210.0;;26.79630261;;
Open;Dividends;HKD;2022-10-20;2318;2318;;;531.06;;67.76402125746;;
Open;Dividends;HKD;2022-10-28;857;857;;;466.76;;59.55924860116;;
Open;Dividends;HKD;2022-11-17;16;16;;;16650.0;;2124.5639926500003;;
Open;Dividends;SGD;2022-01-28;C38U;C38U;;;0.48;;0.36871474175999996;;
Open;Dividends;SGD;2022-01-28;C38U;C38U;;;8.49;;6.52164199488;;
Open;Dividends;SGD;2022-03-15;C38U;C38U;;;0.19;;0.14594958528;;
Open;Dividends;SGD;2022-03-15;C38U;C38U;;;0.5;;0.384077856;;
Open;Dividends;SGD;2022-04-22;D05;D05;;;72.0;;55.307211264;;
Open;Dividends;SGD;2022-05-06;F34;F34;;;840.0;;645.25079808;;
Open;Dividends;SGD;2022-05-20;9CI;9CI;;;36.0;;27.653605632;;
Open;Dividends;SGD;2022-05-20;9CI;9CI;;;144.0;;110.614422528;;
Open;Dividends;SGD;2022-05-20;O39;O39;;;224.0;;172.06687948799998;;
Open;Dividends;SGD;2022-05-25;D05;D05;;;72.0;;55.307211264;;
Open;Dividends;SGD;2022-05-27;BS6;BS6;;;350.0;;268.8544992;;
Open;Dividends;SGD;2022-08-24;F34;F34;;;480.0;;368.71474176;;
Open;Dividends;SGD;2022-08-25;O39;O39;;;224.0;;172.06687948799998;;
Open;Dividends;SGD;2022-08-26;D05;D05;;;72.0;;55.307211264;;
Open;Dividends;SGD;2022-09-09;C38U;C38U;;;1.3;;0.9986024256;;
Open;Dividends;SGD;2022-09-09;C38U;C38U;;;0.06;;0.046089342719999996;;
Open;Dividends;SGD;2022-09-09;C38U;C38U;;;8.31;;6.383373966720001;;
Open;Dividends;SGD;2022-11-24;D05;D05;;;72.0;;55.307211264;;
Open;Dividends;USD;2022-02-01;FCX;FCX;;;37.5;;37.5;;
Open;Dividends;USD;2022-02-01;FCX;FCX;;;37.5;;37.5;;
Open;Dividends;USD;2022-03-10;MSFT;MSFT;;;62.0;;62.0;;
Open;Dividends;USD;2022-03-25;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2022-03-28;BHP;BHP;;;2643.0;;2643.0;;
Open;Dividends;USD;2022-03-28;BHP;BHP;;;957.0;;957.0;;
Open;Dividends;USD;2022-04-07;SOUHY;SOUHY;;;121.78;;121.78;;
Open;Dividends;USD;2022-05-02;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2022-05-11;H78;H78;;;160.0;;160.0;;
Open;Dividends;USD;2022-06-08;9618;9618;;;11.97;;11.97;;
Open;Dividends;USD;2022-06-09;MSFT;MSFT;;;60.76;;60.76;;
Open;Dividends;USD;2022-06-09;MSFT;MSFT;;;1.24;;1.24;;
Open;Dividends;USD;2022-06-24;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2022-08-01;FCX;FCX;;;4.95;;4.95;;
Open;Dividends;USD;2022-08-01;FCX;FCX;;;70.05;;70.05;;
Open;Dividends;USD;2022-09-08;MSFT;MSFT;;;62.0;;62.0;;
Open;Dividends;USD;2022-09-22;BHP;BHP;;;4200.0;;4200.0;;
Open;Dividends;USD;2022-09-30;IVV;IVV;;;190.59;;190.59;;
Open;Dividends;USD;2022-09-30;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2022-10-12;H78;H78;;;60.0;;60.0;;
Open;Dividends;USD;2022-10-13;SOUHY;SOUHY;;;45.0;;45.0;;
Open;Dividends;USD;2022-10-13;SOUHY;SOUHY;;;201.0;;201.0;;
Open;Dividends;USD;2022-11-01;FCX;FCX;;;3.0;;3.0;;
Open;Dividends;USD;2022-11-01;FCX;FCX;;;72.0;;72.0;;
Open;Dividends;USD;2022-12-08;MSFT;MSFT;;;68.0;;68.0;;
Open;Dividends;USD;2022-12-19;IVV;IVV;;;172.36;;172.36;;
Open;Dividends;USD;2022-12-23;NOV;NOV;;;15.0;;15.0;;
Open;Trades;HKD;2021-09-19;1398;1398;Stocks;4.18;-12540.0;3000.0;-1600.1220701400002;-35.33858;O
Open;Trades;HKD;2021-05-10;14;14;Stocks;28.5;-28500.0;1000.0;-3636.6410685;-52.5695;O
Open;Trades;HKD;2021-09-15;200;200;Stocks;9.33;-9330.0;1000.0;-1190.52144453;-31.25191;O
Open;Trades;HKD;2021-04-25;2318;2318;Stocks;86.3;-43150.0;500.0;-5506.00217915;-79.68505;O
Open;Trades;HKD;2021-04-25;390;390;Stocks;3.92;-39200.0;10000.0;-5001.9764872000005;-72.4184;"O;P"
Open;Trades;HKD;2021-05-11;3918;3918;Stocks;7.8;-15600.0;2000.0;-1990.5824796000002;-34.4212;O
Open;Trades;HKD;2021-04-20;700;700;Stocks;614.5;-61450.0;100.0;-7841.10854945;-112.81915;O
Open;Trades;HKD;2021-08-15;700;700;Stocks;455.8;-91160.0;200.0;-11632.14736156;-194.38932;O
Open;Trades;HKD;2021-04-26;939;939;Stocks;6.38;-25520.0;4000.0;-3256.3887743200003;-47.10504;O
Open;Trades;SGD;2021-09-10;C38U;C38U;Stocks;2.0;1.2144;-0.6072;0.9328482966527999;0.0;C
Open;Trades;USD;2021-12-20;BABA;BABA;Stocks;230.0;-46000.0;200.0;-46000.0;0.0;"A;O"
Open;Trades;USD;2021-02-09;FCX;FCX;Stocks;31.38;15690.0;-500.0;15690.0;-2.906249;"C;P"
Open;Trades;USD;2021-01-19;MSFT;MSFT;Stocks;213.0;-21300.0;100.0;-21300.0;-1.0;O
Open;Trades;EUR;2021-03-19;MC;MC 19MAR21 360.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;HKD;2021-08-19;700;700 30AUG21 450.0 P;Equity and Index Options;32.3;6460.0;-2.0;824.3053088600001;-24.0;O
Open;Trades;HKD;2021-08-30;700;700 30AUG21 450.0 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;HKD;2021-09-03;700;700 29JUN22 500.0 P;Equity and Index Options;67.08;13416.0;-2.0;1711.9009324560002;-32.832;O
Open;Trades;HKD;2021-12-06;2800;2800 29DEC22 24.0 P;Equity and Index Options;2.05;1025.0;-1.0;130.791477025;-19.0;O
Open;Trades;HKD;2021-12-20;2800;2800 29DEC22 24.0 P;Equity and Index Options;2.5;1250.0;-1.0;159.50180125;-19.0;O
Open;Trades;USD;2021-01-27;AMZN;AMZN 21JAN22 3300.0 P;Equity and Index Options;460.0;46000.0;-1.0;46000.0;-2.0924;O
Open;Trades;USD;2021-01-15;BABA;BABA 15JAN21 200.0 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-01-15;BABA;BABA 15JAN21 210.0 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-06-18;BABA;BABA 18JUN21 185.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-05-06;BABA;BABA 21JAN22 220.0 P;Equity and Index Options;24.0;4800.0;-2.0;4800.0;-1.57568;O
Open;Trades;USD;2021-05-06;BABA;BABA 21JAN22 230.0 P;Equity and Index Options;29.0;5800.0;-2.0;5800.0;-1.59778;O
Open;Trades;USD;2021-12-20;BABA;BABA 21JAN22 230.0 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"A;C"
Open;Trades;USD;2021-04-19;BABA;BABA 21JAN22 240.0 P;Equity and Index Options;31.3;6260.0;-2.0;6260.0;-1.607946;O
Open;Trades;USD;2021-05-06;BABA;BABA 21JAN22 240.0 P;Equity and Index Options;35.5;7100.0;-2.0;7100.0;-1.62651;O
Open;Trades;USD;2021-07-27;BABA;BABA 18MAR22 180.0 P;Equity and Index Options;24.8;24800.0;-10.0;24800.0;-4.22448;O
Open;Trades;USD;2021-07-26;BABA;BABA 17JUN22 240.0 P;Equity and Index Options;54.65;10930.0;-2.0;10930.0;-0.875343;O
Open;Trades;USD;2021-11-18;BABA;BABA 16SEP22 150.0 P;Equity and Index Options;27.3;2730.0;-1.0;2730.0;-1.027273;O
Open;Trades;USD;2021-11-18;BABA;BABA 16SEP22 165.0 P;Equity and Index Options;36.92;3692.0;-1.0;3692.0;-0.7421792;O
Open;Trades;USD;2021-11-18;BABA;BABA 16DEC22 150.0 P;Equity and Index Options;30.5;3050.0;-1.0;3050.0;-1.028905;O
Open;Trades;USD;2021-01-26;CPRT;CPRT 21JAN22 115.0 P;Equity and Index Options;16.0;1600.0;-1.0;1600.0;-0.26116;O
Open;Trades;USD;2021-01-15;META;FB 15JAN21 155.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-10-22;META;FB 20JAN23 325.0 P;Equity and Index Options;48.15;9630.0;-2.0;9630.0;-1.417813;O
Open;Trades;USD;2021-01-15;FCX;FCX 15JAN21 8.0 P;Equity and Index Options;0.0;0.0;40.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-05-05;FCX;FCX 21JAN22 40.0 C;Equity and Index Options;6.0;3000.0;-5.0;3000.0;-3.7403;"O;P"
Open;Trades;USD;2021-05-07;FCX;FCX 21JAN22 42.0 C;Equity and Index Options;7.1;1420.0;-2.0;1420.0;-1.500982;O
Open;Trades;USD;2021-02-09;FCX;FCX 21JAN22 32.0 P;Equity and Index Options;6.9;3450.0;-5.0;3450.0;-1.605245;O
Open;Trades;USD;2021-05-06;FCX;FCX 21JAN22 32.0 P;Equity and Index Options;2.44;-1220.0;5.0;-1220.0;-2.164;C
Open;Trades;USD;2021-03-19;GLD;GLD 19MAR21 150.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-03-19;GLD;GLD 19MAR21 155.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-01-15;GOOG;GOOG 15JAN21 1280.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-09-28;IVV;IVV 18MAR22 445.0 P;Equity and Index Options;24.5;2450.0;-1.0;2450.0;-0.316645;O
Open;Trades;USD;2021-01-15;MSFT;MSFT 15JAN21 170.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-01-15;MSFT;MSFT 15JAN21 175.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-01-15;MSFT;MSFT 15JAN21 185.0 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-01-15;MSFT;MSFT 15JAN21 190.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-03-19;MSFT;MSFT 19MAR21 140.0 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2021-01-19;MSFT;MSFT 21JAN22 215.0 P;Equity and Index Options;27.0;5400.0;-2.0;5400.0;-1.57094;"O;P"
Open;Corporate Actions;SGD;2021-09-20;9CI;C31;Stocks;;0.0;1200.0;0.0;;
Open;Corporate Actions;SGD;2021-09-20;9CI;C31;Stocks;;1141.2;-1200.0;876.6192985344001;;
Open;Corporate Actions;SGD;2021-09-20;C38U;C38U;Stocks;;0.0;185.6072;0.0;;
Open;Corporate Actions;USD;2021-01-04;NOV;US62955J1034) (NOV;Stocks;;0.0;300.0;0.0;;
Open;Corporate Actions;USD;2021-01-04;NOV;US62955J1034) (NOV.OLD;Stocks;;0.0;-300.0;0.0;;
Open;Transaction Fees;HKD;2021-04-20;700;700;Stocks;614.5;-63.65915;0.0;-8.12299927283515;;
Open;Transaction Fees;HKD;2021-04-25;2318;2318;Stocks;86.3;-45.16505;0.0;-5.763125462837051;;
Open;Transaction Fees;HKD;2021-04-25;390;390;Stocks;3.92;-24.63504;0.0;-3.1434666030926404;;
Open;Transaction Fees;HKD;2021-04-25;390;390;Stocks;3.92;-4.10584;0.0;-0.52391110051544;;
Open;Transaction Fees;HKD;2021-04-25;390;390;Stocks;3.92;-12.31752;0.0;-1.5717333015463202;;
Open;Transaction Fees;HKD;2021-04-26;939;939;Stocks;6.38;-26.68904;0.0;-3.40555996290664;;
Open;Transaction Fees;HKD;2021-05-10;14;14;Stocks;28.5;-29.7695;0.0;-3.7986310978495004;;
Open;Transaction Fees;HKD;2021-05-11;3918;3918;Stocks;7.8;-16.4212;0.0;-2.0953687829492;;
Open;Transaction Fees;HKD;2021-08-15;700;700;Stocks;455.8;-121.46132;0.0;-15.49863945776212;;
Open;Transaction Fees;HKD;2021-09-15;200;200;Stocks;9.33;-13.25191;0.0;-1.6909628120023101;;
Open;Transaction Fees;HKD;2021-09-19;1398;1398;Stocks;4.18;-17.33858;0.0;-2.2124277928937803;;
Open;Withholding Tax;HKD;2021-06-28;386;386;;;-31.38;;-4.00413321858;;
Open;Withholding Tax;HKD;2021-07-27;1398;1398;;;-95.97;;-12.24591029277;;
Open;Withholding Tax;HKD;2021-07-30;857;857;;;-21.21;;-2.7064265636100004;;
Open;Withholding Tax;HKD;2021-08-05;390;390;;;-216.71;;-27.652508279110002;;
Open;Withholding Tax;HKD;2021-08-05;939;939;;;-156.33;;-19.947933271530005;;
Open;Withholding Tax;HKD;2021-09-30;386;386;;;-38.44;;-4.90499939204;;
Open;Withholding Tax;HKD;2021-10-25;2318;2318;;;-52.84;;-6.742460142440001;;
Open;Withholding Tax;HKD;2021-10-29;857;857;;;-31.31;;-3.99520111771;;
Open;Withholding Tax;USD;2021-03-11;MSFT;MSFT;;;-16.8;;-16.8;;
Open;Withholding Tax;USD;2021-05-03;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2021-06-10;MSFT;MSFT;;;-16.8;;-16.8;;
Open;Withholding Tax;USD;2021-08-02;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2021-09-09;MSFT;MSFT;;;-16.8;;-16.8;;
Open;Withholding Tax;USD;2021-11-01;FCX;FCX;;;-22.5;;-22.5;;
Open;Withholding Tax;USD;2021-12-09;MSFT;MSFT;;;-18.6;;-18.6;;
Open;Withholding Tax;USD;2021-12-17;NOV;NOV;;;-4.5;;-4.5;;
Open;Dividends;HKD;2021-03-18;16;16;;;1875.0;;239.252701875;;
Open;Dividends;HKD;2021-04-07;808;808;;;1784.0;;227.64097074400001;;
Open;Dividends;HKD;2021-04-29;5;5;;;2796.85;;356.88209026085;;
Open;Dividends;HKD;2021-05-06;1972;1972;;;3416.0;;435.886522456;;
Open;Dividends;HKD;2021-05-20;2888;2888;;;89.41;;11.408844839810001;;
Open;Dividends;HKD;2021-06-07;700;700;;;320.0;;40.832461120000005;;
Open;Dividends;HKD;2021-06-28;386;386;;;313.8;;40.0413321858;;
Open;Dividends;HKD;2021-07-05;3918;3918;;;291.4;;37.1830599074;;
Open;Dividends;HKD;2021-07-20;66;66;;;490.0;;62.52470609;;
Open;Dividends;HKD;2021-07-27;1398;1398;;;959.73;;122.46293097093002;;
Open;Dividends;HKD;2021-07-30;857;857;;;212.14;;27.06936969374;;
Open;Dividends;HKD;2021-08-05;390;390;;;2167.1;;276.52508279110003;;
Open;Dividends;HKD;2021-08-05;939;939;;;1563.34;;199.48443677294;;
Open;Dividends;HKD;2021-09-06;14;14;;;270.0;;34.45238907;;
Open;Dividends;HKD;2021-09-08;808;808;;;1802.0;;229.93779668200003;;
Open;Dividends;HKD;2021-09-30;386;386;;;384.4;;49.0499939204;;
Open;Dividends;HKD;2021-09-30;5;5;;;1308.18;;166.92565308738003;;
Open;Dividends;HKD;2021-10-05;1972;1972;;;1736.0;;221.516101576;;
Open;Dividends;HKD;2021-10-19;66;66;;;125.0;;15.950180125000001;;
Open;Dividends;HKD;2021-10-22;2888;2888;;;29.9;;3.8152830859;;
Open;Dividends;HKD;2021-10-25;2318;2318;;;528.4;;67.42460142440001;;
Open;Dividends;HKD;2021-10-29;857;857;;;313.06;;39.94690711946;;
Open;Dividends;HKD;2021-11-18;16;16;;;5550.0;;708.1879975500001;;
Open;Dividends;SGD;2021-05-06;F34;F34;;;520.0;;399.44097024;;
Open;Dividends;SGD;2021-05-06;F34;F34;;;720.0;;553.07211264;;
Open;Dividends;SGD;2021-05-18;9CI;C31;;;108.0;;82.960816896;;
Open;Dividends;SGD;2021-05-24;D05;D05;;;36.0;;27.653605632;;
Open;Dividends;SGD;2021-05-28;BS6;BS6;;;315.0;;241.96904928;;
Open;Dividends;SGD;2021-06-25;D05;D05;;;36.0;;27.653605632;;
Open;Dividends;SGD;2021-06-29;O39;O39;;;127.2;;97.7094065664;;
Open;Dividends;SGD;2021-08-26;D05;D05;;;66.0;;50.698276992;;
Open;Dividends;SGD;2021-08-26;O39;O39;;;200.0;;153.6311424;;
Open;Dividends;SGD;2021-08-27;F34;F34;;;400.0;;307.2622848;;
Open;Dividends;SGD;2021-11-26;D05;D05;;;66.0;;50.698276992;;
Open;Dividends;USD;2021-03-11;MSFT;MSFT;;;56.0;;56.0;;
Open;Dividends;USD;2021-03-23;BHP;BHP;;;2424.0;;2424.0;;
Open;Dividends;USD;2021-04-08;SOUHY;SOUHY;;;21.0;;21.0;;
Open;Dividends;USD;2021-05-03;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2021-05-12;H78;H78;;;160.0;;160.0;;
Open;Dividends;USD;2021-06-10;MSFT;MSFT;;;56.0;;56.0;;
Open;Dividends;USD;2021-08-02;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2021-09-09;MSFT;MSFT;;;56.0;;56.0;;
Open;Dividends;USD;2021-09-21;BHP;BHP;;;4800.0;;4800.0;;
Open;Dividends;USD;2021-10-07;SOUHY;SOUHY;;;52.5;;52.5;;
Open;Dividends;USD;2021-10-07;SOUHY;SOUHY;;;30.0;;30.0;;
Open;Dividends;USD;2021-10-13;H78;H78;;;60.0;;60.0;;
Open;Dividends;USD;2021-11-01;FCX;FCX;;;75.0;;75.0;;
Open;Dividends;USD;2021-12-09;MSFT;MSFT;;;62.0;;62.0;;
Open;Dividends;USD;2021-12-17;NOV;NOV;;;15.0;;15.0;;
Open;Trades;HKD;2020-03-18;16;16;Stocks;97.5;-48750.0;500.0;-6220.57024875;-89.31625;O
Open;Trades;HKD;2020-03-18;16;16;Stocks;96.5;-48250.0;500.0;-6156.769528250001;-88.90275;O
Open;Trades;HKD;2020-07-20;16;16;Stocks;94.05;-47025.0;500.0;-6000.4577630250005;-86.889675;O
Open;Trades;HKD;2020-01-29;1972;1972;Stocks;24.65;-24650.0;1000.0;-3145.3755206500005;-45.38555;O
Open;Trades;HKD;2020-05-04;1972;1972;Stocks;20.9;-20900.0;1000.0;-2666.8701169;-39.5643;O
Open;Trades;HKD;2020-05-24;1972;1972;Stocks;17.78;-35560.0;2000.0;-4537.50724196;-67.40812;"O;P"
Open;Trades;HKD;2020-07-20;1972;1972;Stocks;18.2;-29120.0;1600.0;-3715.75396192;-55.08224;"O;P"
Open;Trades;HKD;2020-07-22;27;27;Stocks;51.5;-51500.0;1000.0;-6571.474211500001;-94.5905;O
Open;Trades;HKD;2020-03-18;2800;2800;Stocks;21.7;-10850.0;500.0;-1384.47563485;-18.29295;O
Open;Trades;HKD;2020-03-31;5;5;Stocks;40.8;-16320.0;400.0;-2082.45551712;-35.44064;O
Open;Trades;HKD;2020-05-14;5;5;Stocks;38.0;-45600.0;1200.0;-5818.625709600001;-83.7112;O
Open;Trades;HKD;2020-05-21;66;66;Stocks;40.0;-20000.0;500.0;-2552.02882;-38.54;O
Open;Trades;HKD;2020-09-29;700;700;Stocks;530.0;-53000.0;100.0;-6762.876373000001;-101.981;"A;O"
Open;Trades;HKD;2020-04-23;808;808;Stocks;2.38;-23800.0;10000.0;-3036.9142958;-48.6826;"O;P"
Open;Trades;HKD;2020-07-22;808;808;Stocks;2.29;-22900.0;10000.0;-2922.0729989;-41.9383;O
Open;Trades;SGD;2020-07-22;BS6;BS6;Stocks;0.935;-3085.5;3300.0;-2370.144449376;-2.5;O
Open;Trades;SGD;2020-08-26;BS6;BS6;Stocks;0.92;-3404.0;3700.0;-2614.802043648;-2.7232;O
Open;Trades;SGD;2020-07-23;9CI;C31;Stocks;2.83;-3396.0;1200.0;-2608.656797952;-2.7168;O
Open;Trades;SGD;2020-07-22;D05;D05;Stocks;21.2;-4240.0;200.0;-3256.98021888;-3.392;O
Open;Trades;SGD;2020-09-08;F34;F34;Stocks;4.32;-4320.0;1000.0;-3318.43267584;-3.456;O
Open;Trades;SGD;2020-07-22;O39;O39;Stocks;9.13;-3652.0;400.0;-2805.304660224;-2.9216;O
Open;Trades;SGD;2020-08-26;O39;O39;Stocks;8.62;-3448.0;400.0;-2648.600894976;-2.7584;O
Open;Trades;USD;2020-01-06;AMZN;AMZN;Stocks;1900.0;9500.0;-5.0;9500.0;-1.197245;C
Open;Trades;USD;2020-04-13;AMZN;AMZN;Stocks;2146.093;32191.395;-15.0;32191.395;-1.71321483;C
Open;Trades;USD;2020-06-08;AMZN;AMZN;Stocks;2499.5;74985.0;-30.0;74985.0;-2.6607385;C
Open;Trades;USD;2020-06-09;CPRT;CPRT;Stocks;88.35;-8835.0;100.0;-8835.0;-1.0;O
Open;Trades;USD;2020-06-12;CPRT;CPRT;Stocks;85.13;-8513.0;100.0;-8513.0;-1.0;O
Open;Trades;USD;2020-01-17;FCX;FCX;Stocks;15.0;-6000.0;400.0;-6000.0;0.0;"A;O"
Open;Trades;USD;2020-03-18;GLD;GLD;Stocks;141.0;-14100.0;100.0;-14100.0;-1.0;O
Open;Trades;USD;2020-06-10;GLD;GLD;Stocks;161.2;-16120.0;100.0;-16120.0;-1.0;O
Open;Trades;USD;2020-01-07;H78;H78;Stocks;5.6;-1120.0;200.0;-1120.0;-2.0;"O;P"
Open;Trades;USD;2020-05-25;H78;H78;Stocks;3.5;-700.0;200.0;-700.0;-2.0;O
Open;Trades;USD;2020-07-20;H78;H78;Stocks;3.97;-2382.0;600.0;-2382.0;-2.0;O
Open;Trades;USD;2020-03-18;SOUHY;SOUHY;Stocks;4.85;-485.0;100.0;-485.0;-1.0;O
Open;Trades;EUR;2020-05-04;MC;MC 19MAR21 360.0 P;Equity and Index Options;50.8;5080.0;-1.0;5513.06886716;-1.1;O
Open;Trades;HKD;2020-07-24;27;27 28AUG20 50.0 P;Equity and Index Options;2.18;4360.0;-2.0;556.34228276;-24.0;O
Open;Trades;HKD;2020-08-28;27;27 28AUG20 50.0 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;HKD;2020-07-24;700;700 29SEP20 530.0 P;Equity and Index Options;38.02;3802.0;-1.0;485.14067868200004;-21.0;O
Open;Trades;HKD;2020-09-29;700;700 29SEP20 530.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;-2.0;"A;C"
Open;Trades;USD;2020-04-13;BABA;BABA 17APR20 200.0 P;Equity and Index Options;4.5;900.0;-2.0;900.0;-1.51149;O
Open;Trades;USD;2020-04-17;BABA;BABA 17APR20 200.0 P;Equity and Index Options;0.0;0.0;2.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2020-04-30;BABA;BABA 15JAN21 200.0 P;Equity and Index Options;23.2;4640.0;-2.0;4640.0;-0.994144;O
Open;Trades;USD;2020-04-17;BABA;BABA 15JAN21 210.0 P;Equity and Index Options;21.2;4240.0;-2.0;4240.0;-0.985304;O
Open;Trades;USD;2020-03-23;BABA;BABA 18JUN21 185.0 P;Equity and Index Options;35.0;3500.0;-1.0;3500.0;-1.17315;O
Open;Trades;USD;2020-12-31;BABA;BABA 21JAN22 250.0 P;Equity and Index Options;50.1;10020.0;-2.0;10020.0;-1.673042;"O;P"
Open;Trades;USD;2020-07-10;CPRT;CPRT 21AUG20 85.0 P;Equity and Index Options;5.2;2600.0;-5.0;2600.0;0.46354;O
Open;Trades;USD;2020-08-21;CPRT;CPRT 21AUG20 85.0 P;Equity and Index Options;0.0;0.0;5.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2020-03-23;CPRT;CPRT 18DEC20 60.0 P;Equity and Index Options;15.0;1500.0;-1.0;1500.0;-1.12895;O
Open;Trades;USD;2020-12-18;CPRT;CPRT 18DEC20 60.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"C;Ep"
Open;Trades;USD;2020-03-12;META;FB 15JAN21 155.0 P;Equity and Index Options;23.5;2350.0;-1.0;2350.0;-1.147735;O
Open;Trades;USD;2020-01-17;FCX;FCX 17JAN20 15.0 P;Equity and Index Options;0.0;0.0;4.0;0.0;0.0;"A;C"
Open;Trades;USD;2020-03-06;FCX;FCX 15JAN21 8.0 P;Equity and Index Options;1.25;2500.0;-20.0;2500.0;-14.97125;O
Open;Trades;USD;2020-04-17;FCX;FCX 15JAN21 8.0 P;Equity and Index Options;1.83;1830.0;-10.0;1830.0;-4.498443;O
Open;Trades;USD;2020-04-17;FCX;FCX 15JAN21 8.0 P;Equity and Index Options;1.84;1840.0;-10.0;1840.0;-4.498664;"O;P"
Open;Trades;USD;2020-03-27;GLD;GLD 19MAR21 150.0 P;Equity and Index Options;15.18;1518.0;-1.0;1518.0;-0.7593478;O
Open;Trades;USD;2020-03-27;GLD;GLD 19MAR21 155.0 P;Equity and Index Options;18.08;1808.0;-1.0;1808.0;-0.7657568;O
Open;Trades;USD;2020-04-17;GOOG;GOOG 15JAN21 1280.0 P;Equity and Index Options;141.0;14100.0;-1.0;14100.0;-0.54741;O
Open;Trades;USD;2020-02-27;MSFT;MSFT 15JAN21 170.0 P;Equity and Index Options;19.8;1980.0;-1.0;1980.0;-1.139558;O
Open;Trades;USD;2020-02-27;MSFT;MSFT 15JAN21 175.0 P;Equity and Index Options;22.95;2295.0;-1.0;2295.0;-1.1465195;O
Open;Trades;USD;2020-02-07;MSFT;MSFT 15JAN21 185.0 P;Equity and Index Options;17.0;1700.0;-1.0;1700.0;-1.13099;O
Open;Trades;USD;2020-02-27;MSFT;MSFT 15JAN21 185.0 P;Equity and Index Options;30.0;3000.0;-1.0;3000.0;-1.1621;O
Open;Trades;USD;2020-02-07;MSFT;MSFT 15JAN21 190.0 P;Equity and Index Options;19.5;1950.0;-1.0;1950.0;-0.836165;O
Open;Trades;USD;2020-03-12;MSFT;MSFT 19MAR21 140.0 P;Equity and Index Options;21.99;4398.0;-2.0;4398.0;-0.9887958;O
Open;Transaction Fees;HKD;2020-01-29;1972;1972;Stocks;24.65;-25.66555;0.0;-3.27496116405755;;
Open;Transaction Fees;HKD;2020-03-18;16;16;Stocks;97.5;-50.31625;0.0;-6.42042600571625;;
Open;Transaction Fees;HKD;2020-03-18;16;16;Stocks;96.5;-50.30275;0.0;-6.4187033862627505;;
Open;Transaction Fees;HKD;2020-03-18;2800;2800;Stocks;21.7;-0.29295;0.0;-0.03738084214095;;
Open;Transaction Fees;HKD;2020-03-31;5;5;Stocks;40.8;-17.44064;0.0;-2.22545079596224;;
Open;Transaction Fees;HKD;2020-04-23;808;808;Stocks;2.38;-3.06426;0.0;-0.39100399159866;;
Open;Transaction Fees;HKD;2020-04-23;808;808;Stocks;2.38;-3.06426;0.0;-0.39100399159866;;
Open;Transaction Fees;HKD;2020-04-23;808;808;Stocks;2.38;-3.06426;0.0;-0.39100399159866;;
Open;Transaction Fees;HKD;2020-04-23;808;808;Stocks;2.38;-3.06426;0.0;-0.39100399159866;;
Open;Transaction Fees;HKD;2020-04-23;808;808;Stocks;2.38;-3.06426;0.0;-0.39100399159866;;
Open;Transaction Fees;HKD;2020-04-23;808;808;Stocks;2.38;-3.06426;0.0;-0.39100399159866;;
Open;Transaction Fees;HKD;2020-04-23;808;808;Stocks;2.38;-3.06426;0.0;-0.39100399159866;;
Open;Transaction Fees;HKD;2020-04-23;808;808;Stocks;2.38;-3.06426;0.0;-0.39100399159866;;
Open;Transaction Fees;HKD;2020-04-23;808;808;Stocks;2.38;-5.12852;0.0;-0.6544065421973201;;
Open;Transaction Fees;HKD;2020-05-04;1972;1972;Stocks;20.9;-21.5643;0.0;-2.7516357541563004;;
Open;Transaction Fees;HKD;2020-05-14;5;5;Stocks;38.0;-47.2312;0.0;-6.0267691801592;;
Open;Transaction Fees;HKD;2020-05-21;66;66;Stocks;40.0;-20.54;0.0;-2.62093359814;;
Open;Transaction Fees;HKD;2020-05-24;1972;1972;Stocks;17.78;-4.096012;0.0;-0.5226570335532921;;
Open;Transaction Fees;HKD;2020-05-24;1972;1972;Stocks;17.78;-4.096012;0.0;-0.5226570335532921;;
Open;Transaction Fees;HKD;2020-05-24;1972;1972;Stocks;17.78;-15.384048;0.0;-1.9630266932131681;;
Open;Transaction Fees;HKD;2020-05-24;1972;1972;Stocks;17.78;-15.384048;0.0;-1.9630266932131681;;
Open;Transaction Fees;HKD;2020-07-20;16;16;Stocks;94.05;-49.269675;0.0;-6.286881527601675;;
Open;Transaction Fees;HKD;2020-07-20;1972;1972;Stocks;18.2;-8.19656;0.0;-1.0458928672429602;;
Open;Transaction Fees;HKD;2020-07-20;1972;1972;Stocks;18.2;-8.19656;0.0;-1.0458928672429602;;
Open;Transaction Fees;HKD;2020-07-20;1972;1972;Stocks;18.2;-4.09828;0.0;-0.5229464336214801;;
Open;Transaction Fees;HKD;2020-07-20;1972;1972;Stocks;18.2;-11.29484;0.0;-1.4412378598644402;;
Open;Transaction Fees;HKD;2020-07-22;808;808;Stocks;2.29;-23.6183;0.0;-3.0137291139703004;;
Open;Transaction Fees;HKD;2020-07-22;27;27;Stocks;51.5;-53.3905;0.0;-6.812704735710501;;
Open;Transaction Fees;HKD;2020-09-29;700;700;Stocks;530.0;-54.431;0.0;-6.945474035071;;
Open;Withholding Tax;HKD;2020-06-19;386;386;;;-41.54;;-5.30056385914;;
Open;Withholding Tax;HKD;2020-07-21;1398;1398;;;-74.27;;-9.47695902307;;
Open;Withholding Tax;HKD;2020-07-31;857;857;;;-14.44;;-1.8425648080400001;;
Open;Withholding Tax;HKD;2020-11-05;386;386;;;-15.98;;-2.0390710271800003;;
Open;Withholding Tax;HKD;2020-11-13;857;857;;;-19.59;;-2.49971222919;;
Open;Withholding Tax;USD;2020-02-03;FCX;FCX;;;-16.5;;-16.5;;
Open;Withholding Tax;USD;2020-03-27;NOV;NOV;;;-4.5;;-4.5;;
Open;Dividends;HKD;2020-05-07;1972;1972;;;590.0;;75.28485019;;
Open;Dividends;HKD;2020-05-29;2800;2800;;;45.0;;5.742064845000001;;
Open;Dividends;HKD;2020-06-19;386;386;;;415.4;;53.0056385914;;
Open;Dividends;HKD;2020-07-02;200;200;;;30.1;;3.8408033741000005;;
Open;Dividends;HKD;2020-07-21;1398;1398;;;862.3;;110.0307225743;;
Open;Dividends;HKD;2020-07-30;2828;2828;;;488.0;;62.269503208;;
Open;Dividends;HKD;2020-07-31;857;857;;;144.4;;18.425648080400002;;
Open;Dividends;HKD;2020-09-09;808;808;;;1798.0;;229.42739091800001;;
Open;Dividends;HKD;2020-10-06;1972;1972;;;1680.0;;214.37042088;;
Open;Dividends;HKD;2020-10-09;66;66;;;5.75;;0.73370828575;;
Open;Dividends;HKD;2020-10-09;66;66;;;119.25;;15.216471839250001;;
Open;Dividends;HKD;2020-11-05;386;386;;;159.8;;20.390710271800003;;
Open;Dividends;HKD;2020-11-13;857;857;;;195.86;;24.992018234260005;;
Open;Dividends;HKD;2020-11-19;16;16;;;5550.0;;708.1879975500001;;
Open;Dividends;SGD;2020-06-24;F34;F34;;;665.0;;510.82354848;;
Open;Dividends;SGD;2020-08-27;F34;F34;;;280.0;;215.08359936;;
Open;Dividends;SGD;2020-10-05;D05;D05;;;36.0;;27.653605632;;
Open;Dividends;SGD;2020-10-07;O39;O39;;;63.6;;48.8547032832;;
Open;Dividends;SGD;2020-12-29;D05;D05;;;36.0;;27.653605632;;
Open;Dividends;USD;2020-02-03;FCX;FCX;;;55.0;;55.0;;
Open;Dividends;USD;2020-03-24;BHP;BHP;;;1560.0;;1560.0;;
Open;Dividends;USD;2020-03-27;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2020-04-02;SOUHY;SOUHY;;;11.0;;11.0;;
Open;Dividends;USD;2020-04-02;SOUHY;SOUHY;;;11.0;;11.0;;
Open;Dividends;USD;2020-05-13;H78;H78;;;32.0;;32.0;;
Open;Dividends;USD;2020-09-22;BHP;BHP;;;1320.0;;1320.0;;
Open;Dividends;USD;2020-10-08;SOUHY;SOUHY;;;15.0;;15.0;;
Open;Dividends;USD;2020-10-14;H78;H78;;;60.0;;60.0;;
Open;Trades;HKD;2019-03-08;1398;1398;Stocks;5.9;-17700.0;3000.0;-2258.5455057000004;-36.4779;O
Open;Trades;USD;2019-02-11;AMZN;AMZN;Stocks;1800.0;-180000.0;100.0;-180000.0;0.0;"A;O"
Open;Trades;USD;2019-02-19;AMZN;AMZN;Stocks;1628.88;81444.0;-50.0;81444.0;-2.064722;C
Open;Trades;USD;2019-10-14;FCX;FCX;Stocks;15.0;-1500.0;100.0;-1500.0;0.0;"A;O"
Open;Trades;USD;2019-02-11;AMZN;AMZN 15FEB19 1800.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Trades;USD;2019-03-08;FCX;FCX 17JAN20 15.0 P;Equity and Index Options;3.8;1900.0;-5.0;1900.0;-3.9787;O
Open;Trades;USD;2019-10-14;FCX;FCX 17JAN20 15.0 P;Equity and Index Options;0.0;0.0;1.0;0.0;0.0;"A;C"
Open;Transaction Fees;HKD;2019-03-08;1398;1398;Stocks;5.9;-18.4779;0.0;-2.3578066666539006;;
Open;Withholding Tax;HKD;2019-06-21;386;386;;;-60.6;;-7.732647324600001;;
Open;Withholding Tax;HKD;2019-07-23;1398;1398;;;-85.12;;-10.861434657920002;;
Open;Withholding Tax;HKD;2019-08-02;857;857;;;-20.47;;-2.61200149727;;
Open;Withholding Tax;HKD;2019-09-26;386;386;;;-26.78;;-3.4171665899800003;;
Open;Withholding Tax;HKD;2019-11-01;857;857;;;-17.26;;-2.2024008716600005;;
Open;Withholding Tax;USD;2019-02-01;FCX;FCX;;;-15.0;;-15.0;;
Open;Withholding Tax;USD;2019-03-29;NOV;NOV;;;-4.5;;-4.5;;
Open;Withholding Tax;USD;2019-05-01;FCX;FCX;;;-15.0;;-15.0;;
Open;Withholding Tax;USD;2019-06-28;NOV;NOV;;;-4.5;;-4.5;;
Open;Withholding Tax;USD;2019-08-01;FCX;FCX;;;-15.0;;-15.0;;
Open;Withholding Tax;USD;2019-09-27;NOV;NOV;;;-4.5;;-4.5;;
Open;Withholding Tax;USD;2019-11-01;FCX;FCX;;;-15.0;;-15.0;;
Open;Withholding Tax;USD;2019-12-20;NOV;NOV;;;-4.5;;-4.5;;
Open;Dividends;CNH;2019-07-31;3188;3188;;;390.0;;58.091925839999995;;
Open;Dividends;HKD;2019-01-04;200;200;;;24.38;;3.1109231315800003;;
Open;Dividends;HKD;2019-04-08;5;5;;;1318.35;;168.22335974235;;
Open;Dividends;HKD;2019-05-16;2888;2888;;;150.56;;19.21167295696;;
Open;Dividends;HKD;2019-06-21;386;386;;;606.0;;77.326473246;;
Open;Dividends;HKD;2019-07-05;200;200;;;23.5;;2.9986338635000003;;
Open;Dividends;HKD;2019-07-05;5;5;;;625.02;;79.75345265382;;
Open;Dividends;HKD;2019-07-23;1398;1398;;;854.32;;109.01246307512001;;
Open;Dividends;HKD;2019-07-30;2828;2828;;;640.0;;81.66492224000001;;
Open;Dividends;HKD;2019-08-02;857;857;;;204.72;;26.12256700152;;
Open;Dividends;HKD;2019-09-26;386;386;;;267.8;;34.171665899800004;;
Open;Dividends;HKD;2019-09-26;5;5;;;625.44;;79.80704525904001;;
Open;Dividends;HKD;2019-09-27;2828;2828;;;520.0;;66.35274932;;
Open;Dividends;HKD;2019-10-04;200;200;;;61.1;;7.796448045100001;;
Open;Dividends;HKD;2019-10-21;2888;2888;;;70.24;;8.96272521584;;
Open;Dividends;HKD;2019-11-01;857;857;;;172.56;;22.01890465896;;
Open;Dividends;HKD;2019-11-20;5;5;;;626.63;;79.95889097383001;;
Open;Dividends;SGD;2019-05-16;F34;F34;;;490.0;;376.39629888;;
Open;Dividends;SGD;2019-08-30;F34;F34;;;210.0;;161.31269952;;
Open;Dividends;USD;2019-01-30;BHP;BHP;;;2448.0;;2448.0;;
Open;Dividends;USD;2019-02-01;FCX;FCX;;;50.0;;50.0;;
Open;Dividends;USD;2019-03-26;BHP;BHP;;;1320.0;;1320.0;;
Open;Dividends;USD;2019-03-29;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2019-04-04;SOUHY;SOUHY;;;68.0;;68.0;;
Open;Dividends;USD;2019-05-01;FCX;FCX;;;50.0;;50.0;;
Open;Dividends;USD;2019-06-28;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2019-08-01;FCX;FCX;;;50.0;;50.0;;
Open;Dividends;USD;2019-09-25;BHP;BHP;;;1872.0;;1872.0;;
Open;Dividends;USD;2019-09-27;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2019-10-10;SOUHY;SOUHY;;;28.0;;28.0;;
Open;Dividends;USD;2019-11-01;FCX;FCX;;;50.0;;50.0;;
Open;Dividends;USD;2019-12-20;NOV;NOV;;;15.0;;15.0;;
Open;Trades;HKD;2018-01-01;1398;1398;Stocks;6.48;6480.0;-1000.0;826.8573376800001;-25.17496;C
Open;Trades;HKD;2018-02-05;215;215;Stocks;3.35;6700.0;-2000.0;854.9296547;-25.1809;C
Open;Trades;HKD;2018-02-19;215;215;Stocks;3.4;6800.0;-2000.0;867.6897988000001;-25.1836;C
Open;Trades;USD;2018-08-17;FCX;FCX;Stocks;21.0;-21000.0;1000.0;-21000.0;0.0;"A;O"
Open;Trades;USD;2018-10-26;AMZN;AMZN 15FEB19 1800.0 P;Equity and Index Options;216.21;21621.0;-1.0;21621.0;-1.367373;O
Open;Trades;USD;2018-01-18;FCX;FCX 17AUG18 21.0 P;Equity and Index Options;3.08;3080.0;-10.0;3080.0;-5.006148;O
Open;Trades;USD;2018-08-17;FCX;FCX 17AUG18 21.0 P;Equity and Index Options;0.0;0.0;10.0;0.0;0.0;"A;C"
Open;Transaction Fees;HKD;2018-01-01;1398;1398;Stocks;6.48;-7.17496;0.0;-0.91553523511736;;
Open;Transaction Fees;HKD;2018-02-05;215;215;Stocks;3.35;-7.1809;0.0;-0.9162931876769002;;
Open;Transaction Fees;HKD;2018-02-19;215;215;Stocks;3.4;-7.1836;0.0;-0.9166377115676001;;
Open;Withholding Tax;HKD;2018-06-14;386;386;;;-98.64;;-12.58660614024;;
Open;Withholding Tax;HKD;2018-07-26;857;857;;;-14.86;;-1.89615741326;;
Open;Withholding Tax;HKD;2018-09-21;386;386;;;-36.5;;-4.657452596500001;;
Open;Withholding Tax;HKD;2018-11-01;857;857;;;-20.39;;-2.6017933819900003;;
Open;Withholding Tax;USD;2018-03-30;NOV;NOV;;;-1.5;;-1.5;;
Open;Withholding Tax;USD;2018-03-30;NOV;NOV;;;1.5;;1.5;;
Open;Withholding Tax;USD;2018-03-30;NOV;NOV;;;-4.5;;-4.5;;
Open;Withholding Tax;USD;2018-06-29;NOV;NOV;;;-1.5;;-1.5;;
Open;Withholding Tax;USD;2018-06-29;NOV;NOV;;;1.5;;1.5;;
Open;Withholding Tax;USD;2018-06-29;NOV;NOV;;;-4.5;;-4.5;;
Open;Withholding Tax;USD;2018-09-28;NOV;NOV;;;-4.5;;-4.5;;
Open;Withholding Tax;USD;2018-11-01;FCX;FCX;;;-15.0;;-15.0;;
Open;Withholding Tax;USD;2018-12-21;NOV;NOV;;;-4.5;;-4.5;;
Open;Dividends;CNH;2018-07-26;3188;3188;;;350.0;;52.1337796;;
Open;Dividends;HKD;2018-04-06;5;5;;;1317.81;;168.15445496421;;
Open;Dividends;HKD;2018-05-17;2888;2888;;;110.45;;14.093579158450002;;
Open;Dividends;HKD;2018-06-14;386;386;;;986.4;;125.8660614024;;
Open;Dividends;HKD;2018-07-04;200;200;;;40.0;;5.104057640000001;;
Open;Dividends;HKD;2018-07-05;5;5;;;627.87;;80.11711676067;;
Open;Dividends;HKD;2018-07-26;857;857;;;148.62;;18.96412616142;;
Open;Dividends;HKD;2018-07-30;2828;2828;;;440.0;;56.14463404000001;;
Open;Dividends;HKD;2018-09-21;386;386;;;365.0;;46.57452596500001;;
Open;Dividends;HKD;2018-09-27;5;5;;;627.73;;80.09925255893;;
Open;Dividends;HKD;2018-09-28;2828;2828;;;800.0;;102.08115280000001;;
Open;Dividends;HKD;2018-10-05;200;200;;;45.0;;5.742064845000001;;
Open;Dividends;HKD;2018-10-22;2888;2888;;;60.13;;7.672674647330001;;
Open;Dividends;HKD;2018-11-01;857;857;;;203.88;;26.015381791080003;;
Open;Dividends;HKD;2018-11-21;5;5;;;626.32;;79.91933452712001;;
Open;Dividends;SGD;2018-05-16;F34;F34;;;490.0;;376.39629888;;
Open;Dividends;SGD;2018-08-31;F34;F34;;;245.0;;188.19814944;;
Open;Dividends;USD;2018-03-27;BHP;BHP;;;1320.0;;1320.0;;
Open;Dividends;USD;2018-03-30;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2018-04-05;SOUHY;SOUHY;;;73.0;;73.0;;
Open;Dividends;USD;2018-06-29;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2018-09-25;BHP;BHP;;;1512.0;;1512.0;;
Open;Dividends;USD;2018-09-28;NOV;NOV;;;15.0;;15.0;;
Open;Dividends;USD;2018-10-11;SOUHY;SOUHY;;;62.0;;62.0;;
Open;Dividends;USD;2018-11-01;FCX;FCX;;;50.0;;50.0;;
Open;Dividends;USD;2018-12-21;NOV;NOV;;;15.0;;15.0;;
Open;Withholding Tax;HKD;2025-09-25;386;386;;;-19.34;;-2.46781186894;;
Open;Withholding Tax;HKD;2025-10-23;857;857;;;-48.11;;-6.138905326510001;;
Open;Withholding Tax;HKD;2025-10-24;2318;2318;;;-52.02;;-6.637826960820001;;
Open;Withholding Tax;HKD;2025-12-23;390;390;;;-89.85;;-11.46498947385;;
Open;Dividends;HKD;2025-09-16;215;215;;;1140.0;;145.46564274000002;;
Open;Dividends;HKD;2025-09-23;1299;1299;;;294.0;;37.514823654000004;;
Open;Dividends;HKD;2025-09-25;386;386;;;193.4;;24.6781186894;;
Open;Dividends;HKD;2025-09-26;1883;1883;;;600.0;;76.5608646;;
Open;Dividends;HKD;2025-09-29;2828;2828;;;26.5;;3.3814381865;;
Open;Dividends;HKD;2025-09-29;2828;2828;;;173.5;;22.1388500135;;
Open;Dividends;HKD;2025-09-30;3918;3918;;;159.42;;20.34222172422;;
Open;Dividends;HKD;2025-10-09;1972;1972;;;1960.0;;250.09882436;;
Open;Dividends;HKD;2025-10-23;857;857;;;482.1;;61.516654706100006;;
Open;Dividends;HKD;2025-10-24;2318;2318;;;520.24;;66.38337366584001;;
Open;Dividends;HKD;2025-10-31;27;27;;;700.0;;89.32100870000001;;
Open;Dividends;HKD;2025-11-20;16;16;;;12600.0;;1607.7781566;;
Open;Dividends;HKD;2025-11-28;2800;2800;;;825.0;;105.27118882500001;;
Open;Dividends;HKD;2025-12-18;5;5;;;1866.53;;238.17191766973002;;
Open;Dividends;HKD;2025-12-23;390;390;;;898.95;;114.70731538695001;;
Open;Dividends;CNH;2022-07-29;3188;3188;;;370.0;;55.11285272;;
Open;Dividends;HKD;2022-05-26;215;215;;;2605.0;;332.401753805;;
Open;Dividends;HKD;2022-05-31;2800;2800;;;40.0;;5.104057640000001;;
Open;Dividends;HKD;2022-06-13;1883;1883;;;1700.0;;216.92244970000002;;
Open;Dividends;HKD;2022-07-28;2828;2828;;;460.0;;58.69666286;;
Open;Dividends;HKD;2022-09-02;215;215;;;1140.0;;145.46564274000002;;
Open;Dividends;HKD;2022-09-29;2828;2828;;;283.5;;36.175008523500004;;
Open;Dividends;HKD;2022-09-29;2828;2828;;;76.5;;9.761510236500001;;
Open;Dividends;HKD;2022-09-30;1883;1883;;;600.0;;76.5608646;;
Open;Dividends;HKD;2022-11-30;2800;2800;;;280.0;;35.728403480000004;;
Open;Dividends;CNH;2021-07-30;3188;3188;;;243.6;;36.285110601599996;;
Open;Dividends;CNH;2021-07-30;3188;3188;;;56.4;;8.4009861984;;
Open;Dividends;HKD;2021-05-26;215;215;;;2605.0;;332.401753805;;
Open;Dividends;HKD;2021-05-31;2800;2800;;;12.22;;1.5592896090200001;;
Open;Dividends;HKD;2021-05-31;2800;2800;;;52.78;;6.734804055980001;;
Open;Dividends;HKD;2021-06-04;1883;1883;;;1600.0;;204.16230560000002;;
Open;Dividends;HKD;2021-07-29;2828;2828;;;8.8;;1.1228926808000002;;
Open;Dividends;HKD;2021-07-29;2828;2828;;;311.2;;39.7095684392;;
Open;Dividends;HKD;2021-09-03;215;215;;;1109.72;;141.60187110652;;
Open;Dividends;HKD;2021-09-03;215;215;;;30.28;;3.8637716334800003;;
Open;Dividends;HKD;2021-09-03;215;215;;;9637.06;;1229.70274300346;;
Open;Dividends;HKD;2021-09-03;215;215;;;262.94;;33.55152289654;;
Open;Dividends;HKD;2021-09-29;1883;1883;;;550.0;;70.18079255;;
Open;Dividends;HKD;2021-09-29;2828;2828;;;396.0;;50.530170636;;
Open;Dividends;HKD;2021-11-30;2800;2800;;;234.9;;29.973578490900003;;
Open;Dividends;HKD;2021-11-30;2800;2800;;;35.1;;4.4788105791;;
Open;Trades;HKD;2020-09-24;1883;1883;Stocks;2.45;-24500.0;10000.0;-3126.2353045000004;-45.2615;O
Open;Trades;HKD;2020-09-02;215;215;Stocks;1.21;-60500.0;50000.0;-7719.887180500001;-111.0335;O
Open;Transaction Fees;HKD;2020-09-02;215;215;Stocks;1.21;-62.6335;0.0;-7.9921248548735;;
Open;Transaction Fees;HKD;2020-09-24;1883;1883;Stocks;2.45;-25.6615;0.0;-3.2744443782215003;;
Open;Dividends;CNH;2020-07-31;3188;3188;;;380.0;;56.60238928;;
Open;Dividends;HKD;2020-09-29;2828;2828;;;9.0;;1.148412969;;
Open;Dividends;HKD;2020-09-29;2828;2828;;;591.0;;75.41245163100001;;
Open;Dividends;HKD;2020-11-30;2800;2800;;;2.64;;0.33686780424000007;;
Open;Dividends;HKD;2020-11-30;2800;2800;;;327.36;;41.771607725760006;;
Open;Trades;USD;2026-11-13;TSM;TSM 01/15/2027 390.00 P;Equity and Index Options;23.63;2362.29;-1.0;2362.29;-0.71;O
Open;Trades;USD;2026-11-13;NVDA;NVDA 01/15/2027 150.00 P;Equity and Index Options;9.55;954.32;-1.0;954.32;-0.68;O
Open;Trades;USD;2026-11-12;CPRT;CPRT 12/18/2026 27.50 P;Equity and Index Options;0.25;-256.61;10.0;-256.61;-6.61;C
Open;Trades;USD;2026-09-24;CPRT;CPRT 12/18/2026 27.50 P;Equity and Index Options;1.45;1443.32;-10.0;1443.32;-6.68;O
Open;Trades;USD;2026-09-18;CPRT;CPRT 09/18/2026 25.00 P;Equity and Index Options;0.0;0.0;5.0;0.0;;"Ep;C"
Open;Trades;USD;2026-09-18;CPRT;CPRT 09/18/2026 27.50 P;Equity and Index Options;0.0;0.0;10.0;0.0;;"Ep;C"
Open;Trades;USD;2026-09-18;MSFT;MSFT 09/18/2026 520.00 C;Equity and Index Options;0.0;0.0;1.0;0.0;;"Ep;C"
Open;Withholding Tax;USD;2026-09-18;IVV;IVV;Stocks;;-6.61;;-6.61;;
Open;Dividends;USD;2026-09-18;IVV;IVV;Stocks;;22.03;;22.03;;
Open;Withholding Tax;USD;2026-09-10;MSFT;MSFT;Stocks;;-27.3;;-27.3;;
Open;Dividends;USD;2026-09-10;MSFT;MSFT;Stocks;;91.0;;91.0;;
Open;Trades;USD;2026-08-06;CPRT;CPRT 09/18/2026 27.50 P;Equity and Index Options;1.0;993.32;-10.0;993.32;-6.68;O
Open;Trades;USD;2026-08-04;MSFT;MSFT 09/18/2026 520.00 C;Equity and Index Options;13.5;1349.31;-1.0;1349.31;-0.69;O
Open;Trades;USD;2026-08-04;CPRT;CPRT 09/18/2026 25.00 P;Equity and Index Options;0.35;171.66;-5.0;171.66;-3.34;O
Open;Trades;USD;2026-08-04;MSFT;MSFT 08/21/2026 355.00 P;Equity and Index Options;0.1;-10.66;1.0;-10.66;-0.66;C
Open;Trades;USD;2026-07-23;MSFT;MSFT 08/21/2026 355.00 P;Equity and Index Options;8.45;844.32;-1.0;844.32;-0.68;O
Open;Withholding Tax;USD;2026-06-18;IVV;IVV;Stocks;;-5.99;;-5.99;;
Open;Dividends;USD;2026-06-18;IVV;IVV;Stocks;;19.96;;19.96;;
Open;Withholding Tax;USD;2026-06-11;MSFT;MSFT;Stocks;;-27.3;;-27.3;;
Open;Dividends;USD;2026-06-11;MSFT;MSFT;Stocks;;91.0;;91.0;;

---

# [open_positions] START  
Symbol;Account;Asset Category;Description;Currency;Current Price;Cost Price;Quantity;Value;Value in USD;Unrealized Gain in USD;Weight
912797UE5 - United States Treasury B 04/15/27;IBKR;Treasury Bills;;USD;98.610896;96.90631;1000.0;98610.9;98610.9;1704.585999999992;0.03955121307523578
912797UX3 - United States Treasury B 05/13/27;IBKR;Treasury Bills;;USD;98.2554;96.625351852;1080.0;106115.83;106115.83;1760.45199984;0.04256131728830684
912797VF1 - United States Treasury B 06/10/27;IBKR;Treasury Bills;;USD;97.88492;96.38057197;2640.0;258416.19;258416.19;3971.4787991999697;0.10364649133899613
912797VQ7 - United States Treasury B 07/08/27;IBKR;Treasury Bills;;USD;97.56518;96.420521978;1820.0;177568.63;177568.63;2083.2776000400027;0.0712198623134735
912797VR5 - United States Treasury B 08/05/27;IBKR;Treasury Bills;;USD;97.226564;96.29921;1000.0;97226.56;97226.56;927.353999999994;0.038995977028220975
AMZN;IBKR;Stocks;AMAZON.COM INC;USD;264.38;207.8670155;300.0;79314.0;79314.0;16953.895349999995;0.03181154328628225
BABA;IBKR;Stocks;ALIBABA GROUP HOLDING-SP ADR;USD;83.64;104.135870349;700.0;58548.0;58548.0;-14347.1092443;0.023482641605835707
BABA 15JAN27 100 C;IBKR;Equity and Index Options;;USD;0.315;2.72447076;-1.0;-31.5;-31.5;240.947076;-1.2634132858232985e-05
BABA 15JAN27 110 C;IBKR;Equity and Index Options;;USD;0.1;1.06450496;-1.0;-10.0;-10.0;96.450496;-4.010835828010472e-06
BABA 15JAN27 75 P;IBKR;Equity and Index Options;;USD;0.65;2.38447777;-1.0;-65.0;-65.0;173.44777700000003;-2.6070432882068064e-05
BABA 15JAN27 90 C;IBKR;Equity and Index Options;;USD;1.525;6.005473;1.0;152.5;152.5;-448.0473;6.116524637715968e-05
BHP;IBKR;Stocks;BHP GROUP LTD-SPON ADR;USD;74.02;35.102226747;1200.0;88824.0;88824.0;46701.327903599995;0.03562584815872021
CASH - Schwab;Schwab;Forex;;USD;1.0;;1.0;;78478.7;;0.031476518169568535
CPRT;IBKR;Stocks;COPART INC;USD;32.31;27.171926655;1100.0;35541.0;35541.0;5651.880679500003;0.014254911616332015
DNOW;IBKR;Stocks;DNOW INC;USD;13.09;26.81106924;25.0;327.25;327.25;-343.026731;0.00013125460247164267
FAST;IBKR;Stocks;FASTENAL CO;USD;52.16;42.17242457;100.0;5216.0;5216.0;998.7575429999999;0.0020920519678902616
FCX;IBKR;Stocks;FREEPORT-MCMORAN INC;USD;50.89;11.2079574;500.0;25445.0;25445.0;19841.0213;0.010205571764372643
Forex;IBKR;Forex;;USD;0.0;;-1.0;;13291.840324692;0.0;0.005331138939446901
GEHC 17JUN27 57.5 P;IBKR;Equity and Index Options;;USD;1.2351;5.33945409;-1.0;-123.51;-123.51;410.435409;-4.953783331175733e-05
GEHC 17JUN27 65 C;IBKR;Equity and Index Options;;USD;16.4305;8.8804028;1.0;1643.05;1643.05;755.0097199999998;0.0006590003807212605
GEHC 17JUN27 80 C;IBKR;Equity and Index Options;;USD;6.9462;3.91948334;-1.0;-694.62;-694.62;-302.671666;-0.00027860067828526335
GLD;IBKR;Stocks;SPDR GOLD SHARES;USD;333.99;376.25228915;200.0;66798.0;66798.0;-8452.457830000003;0.026791581163944346
GLD 15JAN27 315 P;IBKR;Equity and Index Options;;USD;2.6451;15.2304028;1.0;264.51;264.51;-1258.5302800000002;0.00010609061848670498
GOOG;IBKR;Stocks;ALPHABET INC-CL C;USD;278.61;93.120965215;200.0;55722.0;55722.0;37097.806957;0.02234917940083995
GOOG 21JAN28 250 C;IBKR;Equity and Index Options;;USD;65.3399;132.321833;2.0;13067.98;13067.98;-13396.3866;0.005241352238372428
GOOG 21JAN28 250 P;IBKR;Equity and Index Options;;USD;24.1257;13.467856515;-2.0;-4825.14;-4825.14;-2131.5686969999997;-0.0019352844387166446
H78;IBKR;Stocks;HONGKONG LAND HOLDINGS LTD;USD;8.29;4.208;1000.0;8290.0;8290.0;4081.999999999999;0.0033249829014206805
ICE;IBKR;Stocks;INTERCONTINENTAL EXCHANGE IN;USD;176.31;152.14704663;300.0;52893.0;52893.0;7248.886010999999;0.021214513945095787
IVV;IBKR;Stocks;ISHARES CORE S&P 500 ETF;USD;729.86;402.65670378;100.0;72986.0;72986.0;32720.329622;0.029273486374317224
IVV;Schwab;Stocks;ISHARES CORE S&P 500 ETF;USD;693.71;455.0;10.0;6937.1;6937.1;2387.1000000000004;0.002782356922249144
LULU 15JAN27 85 P;IBKR;Equity and Index Options;;USD;1.82;4.59553934;-2.0;-364.0;-364.0;555.1078679999999;-0.00014599442413958116
META;IBKR;Stocks;META PLATFORMS INC-CLASS A;USD;712.46;230.10913779;200.0;142492.0;142492.0;96470.17244200001;0.05715120188048681
META 15JAN27 460 P;IBKR;Equity and Index Options;;USD;0.2533;19.71258137;-1.0;-25.33;-25.33;1945.9281369999999;-1.0159447152350522e-05
META 15JAN27 520 P;IBKR;Equity and Index Options;;USD;0.5769;62.7404795;1.0;57.69;57.69;-6216.35795;2.3138511891792407e-05
META 15JAN27 640 P;IBKR;Equity and Index Options;;USD;5.516;77.2419796;-1.0;-551.6;-551.6;7172.597959999999;-0.0002212377042730576
META 15JAN27 800 C;IBKR;Equity and Index Options;;USD;3.5328;35.535755475;-2.0;-706.56;-706.56;6400.591095;-0.00028338961626390784
MSFT;Schwab;Stocks;MICROSOFT CORP;USD;484.52;470.3566;100.0;48452.0;48452.0;1416.3399999999967;0.019433301753876336
MSFT 15JAN27 420 P;IBKR;Equity and Index Options;;USD;4.425;53.1437823;-2.0;-885.0;-885.0;9743.75646;-0.0003549589707789267
MU 15JAN27 700 P;IBKR;Equity and Index Options;;USD;14.0;55.29338782;-1.0;-1400.0;-1400.0;4129.338782;-0.000561517015921466
MU 15JAN27 760 C;IBKR;Equity and Index Options;;USD;79.2346;86.755473;1.0;7923.46;7923.46;-752.0872999999995;0.0031779697249807847
MU 15JAN27 800 C;IBKR;Equity and Index Options;;USD;56.3;68.94310663;-1.0;-5630.0;-5630.0;1264.3106630000007;-0.002258100571169895
NBIS 17JUN27 120 P;IBKR;Equity and Index Options;;USD;35.7024;43.86570158;-2.0;-7140.48;-7140.48;1632.6603160000004;-0.0028639293013192207
NOV;IBKR;Stocks;NOV INC;USD;17.48;62.158401437;300.0;5244.0;5244.0;-13403.520431100002;0.002103282308208691
NVDA;Moomoo-mom;Stocks;NVIDIA;USD;223.96;0.0;0.4717;105.641932;105.641932;105.64193200000001;4.237124458058459e-05
NVDA;Moomoo-me;Stocks;NVIDIA;USD;223.96;0.0;1.4431;323.196676;323.196676;323.196676;0.00012962888075946922
NVDA 01/15/2027 150.00 P;Schwab;Equity and Index Options;PUT NVIDIA CORP $150 EXP 01/15/27;USD;28.146;9.5432;-1.0;-2814.6;-2814.6;-1860.2800000000002;-0.0011288898521518273
NVDA 15JAN27 145 P;IBKR;Equity and Index Options;;USD;9.6411;7.59437044;-1.0;-964.11;-964.11;-204.67295600000003;-0.00038668869301431753
NVDA 15JAN27 165 C;IBKR;Equity and Index Options;;USD;1.655;12.435473;1.0;165.5;165.5;-1078.0473000000002;6.63793329535733e-05
NVDA 15JAN27 185 C;IBKR;Equity and Index Options;;USD;0.515;5.84440649;-1.0;-51.5;-51.5;532.940649;-2.0655804514253927e-05
NVO;IBKR;Stocks;NOVO-NORDISK A/S-SPONS ADR;USD;38.49;58.2644644;200.0;7698.0;7698.0;-3954.89288;0.0030875414204024607
PDD;IBKR;Stocks;PDD HOLDINGS INC;USD;87.51;84.509226658;500.0;43755.0;43755.0;1500.3866710000011;0.017549412165459816
SKHY 15JAN27 125 P;IBKR;Equity and Index Options;;USD;5.15;11.39193216;-1.0;-515.0;-515.0;624.1932159999999;-0.00020655804514253928
SOUHY;IBKR;Stocks;SOUTH32 - ADR;USD;14.945;7.17;300.0;4483.5;4483.5;2332.5;0.0017982582434884948
TSM;IBKR;Stocks;TAIWAN SEMICONDUCTOR-SP ADR;USD;355.06;181.60807492;300.0;106518.0;106518.0;52035.577524;0.04272262107280194
TSM 01/15/2027 390.00 P;Schwab;Equity and Index Options;PUT TAIWAN SEMICONDUCTOR$390 EXP 01/15/27;USD;75.5268;23.6229;-1.0;-7552.68;-7552.68;-5190.389999999999;-0.0030292559541498128
TSM 19MAR27 310 P;IBKR;Equity and Index Options;;USD;10.15;17.84415929;-1.0;-1015.0;-1015.0;769.415929;-0.0004070998365430628
TSM 19MAR27 360 C;IBKR;Equity and Index Options;;USD;27.5;38.055473;1.0;2750.0;2750.0;-1055.5473;0.0011029798527028797
TSM 19MAR27 400 C;IBKR;Equity and Index Options;;USD;13.2251;21.19409028;-1.0;-1322.51;-1322.51;796.8990280000002;-0.0005304370490902128
UNH;IBKR;Stocks;UNITEDHEALTH GROUP INC;USD;347.28;322.13551065;200.0;69456.0;69456.0;5028.897869999992;0.027857661327029527
UNH 15JAN27 360 P;IBKR;Equity and Index Options;;USD;19.2028;12.18938278;-1.0;-1920.28;-1920.28;-701.3417219999999;-0.0007701927823811947
UNH 17JUN27 360 P;IBKR;Equity and Index Options;;USD;38.0907;21.4891912;-1.0;-3809.07;-3809.07;-1660.1508799999997;-0.0015277554427399846
9CI;IBKR;Stocks;CAPITALAND INVESTMENT LTD/SI;SGD;2.19;2.323057932;1200.0;2628.0;2018.713211136;-122.65105259124935;0.0008096727273702336
BS6;IBKR;Stocks;YANGZIJIANG SHIPBUILDING;SGD;4.42;0.171019587;7000.0;30940.0;23766.73772928;22847.150020954483;0.009532448319952445
BS6;Moomoo-me;Stocks;YZJ Shipbuilding;SGD;4.2;4.015;200.0;840.0;652.6800000000001;28.421761344000075;0.00026177923282258745
C38U;IBKR;Stocks;CAPITALAND INTEGRATED COMMER;SGD;2.2;1.362308617;222.0;488.4;375.1672497408;142.8519874053078;0.00015047342467565527
CGP1;IBKR;Stocks;NOBLE GROUP LTD;SGD;0.0;85.85;50.0;0.0;0.0;-3297.30839376;0.0
D05;IBKR;Stocks;DBS GROUP HOLDINGS LTD;SGD;59.3;18.238145455;220.0;13046.0;10021.359418752;6939.21758509208;0.004019402740210071
F34;IBKR;Stocks;WILMAR INTERNATIONAL LTD;SGD;2.83;3.040549529;9000.0;25470.0;19564.92598464;-1455.6134102423377;0.007847170611156714
CASH - DBS;DBS;Forex;;SGD;0.763247271;;-0.777;;1043.95389;18.47775410253007;0.0004187127664802902
CASH - Moomoo-me;Moomoo-me;Forex;;SGD;0.763247271;;-0.777;;75899.04609;1343.3964121419413;0.03044186133695901
CASH - Moomoo-mom;Moomoo-mom;Forex;;SGD;0.763247271;;-0.777;;7040.27268;124.6112770323598;0.00282373779039073
CASH - OCBC;OCBC;Forex;;SGD;0.763247271;;-0.777;;6154.438290000001;108.93220328133066;0.0024684441594811503
CASH - OCBC Joint;OCBC Joint;Forex;;SGD;0.763247271;;-0.777;;30062.78268;532.1046373023601;0.012057688586263665
CASH - POSB;POSB;Forex;;SGD;0.763247271;;-0.777;;6713.0158200000005;118.81890263214063;0.0026924804364857093
CASH - UOB;UOB;Forex;;SGD;0.763247271;;-0.777;;6898.25262;122.09755322574074;0.0027667758758963103
Forex;IBKR;Forex;;SGD;0.768155712;;-0.76761;;14899.331782;-10.592283;0.005975877372466069
Fullerton SGD Cash Fund;Moomoo-mom;Forex;;SGD;0.763247271;;-0.777;;0.0;0.0;0.0
Fullerton SGD Cash Fund;Moomoo-me;Forex;;SGD;0.763247271;;-0.777;;0.0;0.0;0.0
HMN;IBKR;Stocks;CAPITALAND ASCOTT TRUST;SGD;0.815;0.505252956;68.0;55.42;42.57118955904;16.17950935641264;1.707460523244229e-05
O39;IBKR;Stocks;OVERSEA-CHINESE BANKING CORP;SGD;24.34;8.7231;800.0;19472.0;14957.528024064;9596.96875098624;0.0059992189297386565
P40U;Moomoo-mom;Stocks;StarhillGbl Reit;SGD;0.53;0.555;1200.0;636.0;494.172;-23.04467136000002;0.00019820427627995906
P40U;Moomoo-me;Stocks;StarhillGbl Reit;SGD;0.53;0.5448;4200.0;2226.0;1729.602;-47.748559057919756;0.0006937149669798568
Z74;Moomoo-mom;Stocks;Singtel;SGD;4.3;4.29;100.0;430.0;334.11;0.7681557119999837;0.00013400603584965787
Z74;Moomoo-me;Stocks;Singtel;SGD;4.3;4.88;100.0;430.0;334.11;-44.55303129600001;0.00013400603584965787
Z77;Moomoo-me;Stocks;Singtel 10;SGD;4.29;4.28;120.0;514.8;399.9996;0.9217868543999803;0.00016043327268698573
1299;IBKR;Stocks;AIA GROUP LTD;HKD;69.7;55.302399867;600.0;41820.0;5336.292262620001;1102.2927143475554;0.002140299219565136
1398;IBKR;Stocks;IND & COMM BK OF CHINA - H;HKD;7.64;5.051969413;6000.0;45840.0;5849.25005544;1981.4185935196551;0.002346038168935099
14;IBKR;Stocks;HYSAN DEVELOPMENT CO;HKD;14.77;28.5525695;1000.0;14770.0;1884.6732835700002;-1758.6757288826498;0.0007559115129836695
16;IBKR;Stocks;SUN HUNG KAI PROPERTIES;HKD;103.3;88.851861372;4500.0;464850.0;59315.529848850005;8296.214889152532;0.023790485227519212
1810;IBKR;Stocks;XIAOMI CORP-CLASS B;HKD;24.22;38.85377485;600.0;14532.0;1854.304140612;-1120.3744548777356;0.0007437309483194777
1883;IBKR;Stocks;CITIC TELECOM INTERNATIONAL;HKD;2.3;2.45452615;10000.0;23000.0;2934.8331430000003;-197.1775941218217;0.001177113391917698
1972;IBKR;Stocks;SWIRE PROPERTIES LTD;HKD;24.3;19.720971466;5600.0;136080.0;17364.00409128;3272.0275801836974;0.006964416972702623
200;IBKR;Stocks;MELCO INTERNATIONAL DEVELOP.;HKD;1.86;11.460065577;4000.0;7440.0;949.3547210400001;-4899.928805278787;0.00038077059286381186
215;IBKR;Stocks;HUTCHISON TELECOMM HONG KONG;HKD;1.075;1.21222067;50000.0;53750.0;6858.57745375;-875.4777613492738;0.0027508628180685332
2318;IBKR;Stocks;PING AN INSURANCE GROUP CO-H;HKD;49.62;86.4593701;500.0;24810.0;3165.7917512100003;-2350.3783551461574;0.001269747097977308
27;IBKR;Stocks;GALAXY ENTERTAINMENT GROUP L;HKD;30.96;51.5945905;1000.0;30960.0;3950.5406133600004;-2633.003482244911;0.0015844969832074752
2800;IBKR;Stocks;TRACKER FUND OF HONG KONG-B;HKD;22.2;21.769917967;1500.0;33300.0;4249.127985300001;82.31863073851395;0.0017042554761243192
2828;IBKR;Stocks;HANGSENG CHINA ENT INDEX;HKD;77.22;92.44076825;400.0;30888.0;3941.3533096080005;-776.8767847308196;0.0015808121065023417
2888;IBKR;Stocks;STANDARD CHARTERED PLC;HKD;184.9;55.6;28.0;5177.2;660.6181803452;461.9682569964001;0.0002649631066363611
3188;IBKR;Stocks;CHINAAMC ETF SERIES - CH;HKD;48.4;26.37987258;1000.0;48400.0;6175.909744400001;2809.799989795612;0.0024770560073398514
3690;IBKR;Stocks;MEITUAN-CLASS B;HKD;67.35;231.697888617;60.0;4041.0;515.6374230810001;-1258.2616447702019;0.00020681370507562684
386;IBKR;Stocks;CHINA PETROLEUM & CHEMICAL-H;HKD;4.505;5.815174;2000.0;9010.0;1149.68898341;-334.360180721468;0.0004611213765729764
390;IBKR;Stocks;CHINA RAILWAY GROUP LTD-H;HKD;2.905;3.92724184;10000.0;29050.0;3706.8218610500003;-1304.395318344915;0.0014867453928351794
3918;IBKR;Stocks;NAGACORP LTD;HKD;1.795;7.594013956;2036.0;3654.62;466.33477830742004;-1506.563725667351;0.00018703922366827206
3968;IBKR;Stocks;CHINA MERCHANTS BANK - H;HKD;51.3;39.7833745;500.0;25650.0;3272.9769616500002;734.7690046286726;0.0013127373262038675
5;IBKR;Stocks;HSBC HOLDINGS PLC;HKD;118.8;49.092166333;2400.0;285120.0;36381.72285792;21347.568059754034;0.014592111752329306
66;IBKR;Stocks;MTR CORP;HKD;30.54;40.07708;500.0;15270.0;1948.47400407;-608.4725754661403;0.0007815009345470977
700;IBKR;Stocks;TENCENT HOLDINGS LTD;HKD;341.0;452.856419642;706.0;240746.0;30719.536514986;-10076.766473982452;0.012321101767418179
808;IBKR;Stocks;PROSPERITY REIT;HKD;1.28;2.339531045;20000.0;25600.0;3266.5968896000004;-2703.953762524717;0.0013101783840475249
857;IBKR;Stocks;PETROCHINA CO LTD-H;HKD;9.31;7.7972334;2000.0;18620.0;2375.93883142;386.06239611334144;0.0009529500590220667
939;IBKR;Stocks;CHINA CONSTRUCTION BANK-H;HKD;10.04;6.39177626;4000.0;40160.0;5124.47387056;1862.074425257637;0.002055342339974554
9618;IBKR;Stocks;JD.COM INC-CLASS A;HKD;103.6;285.565311947;19.0;1968.4;251.17067646440003;-441.1616843125827;0.0001007404348109042
CASH - Citic;Citic;Forex;;HKD;0.128244528;;-0.1276;;56493.2093;-285.35623200400005;0.022658498789973436
CASH - StanChart;StanChart;Forex;;HKD;0.128244528;;-0.1276;;1614.1055479999998;-8.153105177440239;0.0006473912362108874
CASH - StanChart AsiaMiles TD;StanChart AsiaMiles TD;Forex;;HKD;0.128244528;;-0.1276;;127600.0;-644.5280000000057;0.051178265165413614
CASH - StanChart AsiaMiles TD;StanChart AsiaMiles TD;Forex;;HKD;0.128244528;;-0.1276;;1276.0;-6.445279999999912;0.0005117826516541362
CASH - StanChart Payroll;StanChart Payroll;Forex;;HKD;0.128244528;;-0.1276;;14971.866888;-75.62529327264019;0.006004970012659404
Forex;IBKR;Forex;;HKD;0.127601441;;-0.12763;;5418.750234;1.212532;0.0021733717581567326
BARCl;IBKR;Stocks;;GBP;4.01;3.5479;1000.0;4010.0;5140.00996396;592.3188539516;0.002061573611978158
Forex;IBKR;Forex;;GBP;1.281797996;;-1.2771;;42162.270585;-155.099986;0.016910594545259
RR. 15JAN27 11 P;IBKR;Equity and Index Options;;GBP;0.0125;0.4636;-1.0;-12.5;-16.022474950000003;578.2190759956001;-6.426351658286029e-06
RRl;IBKR;Stocks;ROLLS-ROYCE HOLDINGS PLC;GBP;14.258;11.090386;100.0;1425.8;1827.5875826968002;406.02412773015425;0.0007330153755507376
Forex;IBKR;Forex;;EUR;1.085249777;;-1.0666;;4691.138471;-82.025770189;0.0018815386253645061
MC;IBKR;Stocks;LVMH MOET HENNESSY LOUIS VUI;EUR;368.05;397.5114;110.0;40485.5;43936.8798467335;-3517.0275558118547;0.017622361186026995
MC 18JUN27 415 P;IBKR;Equity and Index Options;;EUR;61.245;45.9636;-1.0;-6124.5;-6646.6122592365;-1658.41359422478;-0.002665847058423938
RI;IBKR;Stocks;PERNOD-RICARD SA;EUR;68.4;83.7114;100.0;6840.0;7423.10847468;-1661.669343555779;0.0029772869425454705
RI.DRTS;IBKR;Stocks;PERNOD-RICARD SA - DIVIDEND RIGHTS;EUR;2.35;0.0;100.0;235.0;255.033697595;255.033697595;0.0001022898291664014
RMS;IBKR;Stocks;HERMES INTL;EUR;1172.0;1581.624621304;23.0;26956.0;29253.992988812002;-10224.535665249134;0.01173329631918943
RMS 17DEC27 1520 P;IBKR;Equity and Index Options;;EUR;381.8869;193.044;5.0;19094.35;20722.13907945995;10247.085755651666;0.008311309785291389
RMS 17DEC27 1680 P;IBKR;Equity and Index Options;;EUR;521.2277;214.886;-5.0;-26061.39;-28283.11768581003;-16622.86308054005;-0.011343894174208348
RMS 17DEC27 1920 P;IBKR;Equity and Index Options;;EUR;748.2942;388.7186;-1.0;-74829.42;-81208.61136803935;-39022.933971464125;-0.032571440801791064
RMS 18JUN27 1360 P;IBKR;Equity and Index Options;;EUR;231.8287;108.0235;-10.0;-23182.87;-25159.20449771999;-13435.956569144038;-0.010090943880369753
RMS 18JUN27 1440 P;IBKR;Equity and Index Options;;EUR;295.3307;146.389;5.0;14766.54;16025.384242061582;8081.947335550043;0.006427518527569502
SAP;IBKR;Stocks;SAP SE;EUR;187.2;210.1117;100.0;18720.0;20315.87582544;-2486.4917315690927;0.008148364263808657
SAP 15JAN27 205 C;IBKR;Equity and Index Options;;EUR;0.8424;4.7083;-1.0;-84.24;-91.42144121448;419.54671129043004;-3.666763918713895e-05
SAP 19MAR27 185 P;IBKR;Equity and Index Options;;EUR;11.0871;11.0983;-1.0;-1108.71;-1203.2272802576701;1.215479750240059;-0.00048259470848970596
Forex;IBKR;Forex;;CNH;0.148953656;;-0.14899;;969.9249;0.2366;0.00038902095393994734

---

# [pivot_summary] START  
# PORTFOLIO PIVOT SUMMARY

**Report Date :** 2026-12-20  
**Filter      :** Open Positions | Forex Balances | Cash Balances  
**Generated   :** 2026-12-20 22:16:36  

---

## Equity and Index Options

### Schwab

```
             Amount  Quantity  Value in USD
Underlying                                 
NVDA       -2814.60       1.0      -2814.60
TSM        -7552.68       1.0      -7552.68
```

> **SUBTOTAL [Schwab]**  Amount: `     -10,367.28`  Quantity: `           2.00`  Value in USD: `     -10,367.28`

### IBKR

```
              Amount  Quantity  Value in USD
Underlying                                  
BABA           46.00       2.0         46.00
GEHC          824.92       1.0        824.92
GLD           264.51      -1.0        264.51
GOOG         8242.84       0.0       8242.84
LULU         -364.00       2.0       -364.00
MC          -6124.50       1.0      -6646.61
META        -1225.80       3.0      -1225.80
MSFT         -885.00       2.0       -885.00
MU            893.46       1.0        893.46
NBIS        -7140.48       2.0      -7140.48
NVDA         -850.11       1.0       -850.11
RMS        -90212.79       6.0     -97903.41
RR.           -12.50       1.0        -16.02
SAP         -1192.95       2.0      -1294.65
SKHY         -515.00       1.0       -515.00
TSM           412.49       1.0        412.49
UNH         -5729.35       2.0      -5729.35
```

> **SUBTOTAL [IBKR]**  Amount: `    -103,568.26`  Quantity: `          27.00`  Value in USD: `    -111,886.21`

> **SUBTOTAL [Equity and Index Options]**  Amount: `    -113,935.54`  Quantity: `          29.00`  Value in USD: `    -122,253.49`

---

## Forex

### Citic

```
               Amount  Quantity  Value in USD
Underlying                                   
Forex       442736.75      0.13      56493.21
```

> **SUBTOTAL [Citic]**  Amount: `     442,736.75`  Quantity: `           0.13`  Value in USD: `      56,493.21`

### DBS

```
             Amount  Quantity  Value in USD
Underlying                                 
Forex       1343.57      0.78       1043.95
```

> **SUBTOTAL [DBS]**  Amount: `       1,343.57`  Quantity: `           0.78`  Value in USD: `       1,043.95`

### Moomoo-me

```
              Amount  Quantity  Value in USD
Underlying                                  
Forex       97682.17      1.55      75899.05
```

> **SUBTOTAL [Moomoo-me]**  Amount: `      97,682.17`  Quantity: `           1.55`  Value in USD: `      75,899.05`

### Moomoo-mom

```
             Amount  Quantity  Value in USD
Underlying                                 
Forex       9060.84      1.55       7040.27
```

> **SUBTOTAL [Moomoo-mom]**  Amount: `       9,060.84`  Quantity: `           1.55`  Value in USD: `       7,040.27`

### OCBC

```
             Amount  Quantity  Value in USD
Underlying                                 
Forex       7920.77      0.78       6154.44
```

> **SUBTOTAL [OCBC]**  Amount: `       7,920.77`  Quantity: `           0.78`  Value in USD: `       6,154.44`

### OCBC Joint

```
              Amount  Quantity  Value in USD
Underlying                                  
Forex       38690.84      0.78      30062.78
```

> **SUBTOTAL [OCBC Joint]**  Amount: `      38,690.84`  Quantity: `           0.78`  Value in USD: `      30,062.78`

### POSB

```
             Amount  Quantity  Value in USD
Underlying                                 
Forex       8639.66      0.78       6713.02
```

> **SUBTOTAL [POSB]**  Amount: `       8,639.66`  Quantity: `           0.78`  Value in USD: `       6,713.02`

### Schwab

```
                Amount  Quantity  Value in USD
Underlying                                    
CASH - Schwab  78478.7      -1.0       78478.7
```

> **SUBTOTAL [Schwab]**  Amount: `      78,478.70`  Quantity: `          -1.00`  Value in USD: `      78,478.70`

### StanChart

```
              Amount  Quantity  Value in USD
Underlying                                  
Forex       12649.73      0.13       1614.11
```

> **SUBTOTAL [StanChart]**  Amount: `      12,649.73`  Quantity: `           0.13`  Value in USD: `       1,614.11`

### StanChart AsiaMiles TD

```
               Amount  Quantity  Value in USD
Underlying                                   
Forex       1010000.0      0.26      128876.0
```

> **SUBTOTAL [StanChart AsiaMiles TD]**  Amount: `   1,010,000.00`  Quantity: `           0.26`  Value in USD: `     128,876.00`

### StanChart Payroll

```
               Amount  Quantity  Value in USD
Underlying                                   
Forex       117334.38      0.13      14971.87
```

> **SUBTOTAL [StanChart Payroll]**  Amount: `     117,334.38`  Quantity: `           0.13`  Value in USD: `      14,971.87`

### IBKR

```
               Amount  Quantity  Value in USD
Underlying                                   
Forex       119080.87      4.39      81433.26
```

> **SUBTOTAL [IBKR]**  Amount: `     119,080.87`  Quantity: `           4.39`  Value in USD: `      81,433.26`

### UOB

```
             Amount  Quantity  Value in USD
Underlying                                 
Forex       8878.06      0.78       6898.25
```

> **SUBTOTAL [UOB]**  Amount: `       8,878.06`  Quantity: `           0.78`  Value in USD: `       6,898.25`

> **SUBTOTAL [Forex]**  Amount: `   1,952,496.34`  Quantity: `          11.02`  Value in USD: `     495,678.90`

---

## Stocks

### Moomoo-me

```
            Amount  Quantity  Value in USD
Underlying                                
BS6          840.0   -200.00        652.68
NVDA         323.2     -1.44        323.20
P40U        2226.0  -4200.00       1729.60
Z74          430.0   -100.00        334.11
Z77          514.8   -120.00        400.00
```

> **SUBTOTAL [Moomoo-me]**  Amount: `       4,334.00`  Quantity: `      -4,621.44`  Value in USD: `       3,439.59`

### Moomoo-mom

```
            Amount  Quantity  Value in USD
Underlying                                
NVDA        105.64     -0.47        105.64
P40U        636.00  -1200.00        494.17
Z74         430.00   -100.00        334.11
```

> **SUBTOTAL [Moomoo-mom]**  Amount: `       1,171.64`  Quantity: `      -1,300.47`  Value in USD: `         933.92`

### Schwab

```
             Amount  Quantity  Value in USD
Underlying                                 
IVV          6937.1     -10.0        6937.1
MSFT        48452.0    -100.0       48452.0
```

> **SUBTOTAL [Schwab]**  Amount: `      55,389.10`  Quantity: `        -110.00`  Value in USD: `      55,389.10`

### IBKR

```
               Amount  Quantity  Value in USD
Underlying                                   
1299         41820.00    -600.0       5336.29
1398         45840.00   -6000.0       5849.25
14           14770.00   -1000.0       1884.67
16          464850.00   -4500.0      59315.53
1810         14532.00    -600.0       1854.30
1883         23000.00  -10000.0       2934.83
1972        136080.00   -5600.0      17364.00
200           7440.00   -4000.0        949.35
215          53750.00  -50000.0       6858.58
2318         24810.00    -500.0       3165.79
27           30960.00   -1000.0       3950.54
2800         33300.00   -1500.0       4249.13
2828         30888.00    -400.0       3941.35
2888          5177.20     -28.0        660.62
3188         48400.00   -1000.0       6175.91
3690          4041.00     -60.0        515.64
386           9010.00   -2000.0       1149.69
390          29050.00  -10000.0       3706.82
3918          3654.62   -2036.0        466.33
3968         25650.00    -500.0       3272.98
5           285120.00   -2400.0      36381.72
66           15270.00    -500.0       1948.47
700         240746.00    -706.0      30719.54
808          25600.00  -20000.0       3266.60
857          18620.00   -2000.0       2375.94
939          40160.00   -4000.0       5124.47
9618          1968.40     -19.0        251.17
9CI           2628.00   -1200.0       2018.71
AMZN         79314.00    -300.0      79314.00
BABA         58548.00    -700.0      58548.00
BARCl         4010.00   -1000.0       5140.01
BHP          88824.00   -1200.0      88824.00
BS6          30940.00   -7000.0      23766.74
C38U           488.40    -222.0        375.17
CGP              0.00     -50.0          0.00
CPRT         35541.00   -1100.0      35541.00
D05          13046.00    -220.0      10021.36
DNOW           327.25     -25.0        327.25
F34          25470.00   -9000.0      19564.93
FAST          5216.00    -100.0       5216.00
FCX          25445.00    -500.0      25445.00
GLD          66798.00    -200.0      66798.00
GOOG         55722.00    -200.0      55722.00
H78           8290.00   -1000.0       8290.00
HMN             55.42     -68.0         42.57
ICE          52893.00    -300.0      52893.00
IVV          72986.00    -100.0      72986.00
MC           40485.50    -110.0      43936.88
META        142492.00    -200.0     142492.00
NOV           5244.00    -300.0       5244.00
NVO           7698.00    -200.0       7698.00
O39          19472.00    -800.0      14957.53
PDD          43755.00    -500.0      43755.00
RI            6840.00    -100.0       7423.11
RI.DRTS        235.00    -100.0        255.03
RMS          26956.00     -23.0      29253.99
RRl           1425.80    -100.0       1827.59
SAP          18720.00    -100.0      20315.88
SOUHY         4483.50    -300.0       4483.50
TSM         106518.00    -300.0     106518.00
UNH          69456.00    -200.0      69456.00
```

> **SUBTOTAL [IBKR]**  Amount: `   2,794,830.09`  Quantity: `    -158,767.00`  Value in USD: `   1,322,119.78`

> **SUBTOTAL [Stocks]**  Amount: `   2,855,724.83`  Quantity: `    -164,798.91`  Value in USD: `   1,381,882.39`

---

## Treasury Bills

### IBKR

```
               Amount  Quantity  Value in USD
Underlying                                   
912797UE5    98610.90 -100000.0      98610.90
912797UX3   106115.83 -108000.0     106115.83
912797VF1   258416.19 -264000.0     258416.19
912797VQ7   177568.63 -182000.0     177568.63
912797VR5    97226.56 -100000.0      97226.56
```

> **SUBTOTAL [IBKR]**  Amount: `     737,938.11`  Quantity: `    -754,000.00`  Value in USD: `     737,938.11`

> **SUBTOTAL [Treasury Bills]**  Amount: `     737,938.11`  Quantity: `    -754,000.00`  Value in USD: `     737,938.11`

---

> ### GRAND TOTAL  
> Amount: `   5,432,223.74`  Quantity: `    -918,758.90`  Value in USD: `   2,493,245.90`

---

