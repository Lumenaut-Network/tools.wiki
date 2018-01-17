# User Manual
The pool manager has a very specific workflow that you must adopt when using it, it can be broken down in the followind steps:
1. Fetch inflation pool's data on voters, their balances and the pool's balance
2. Build a Transaction Plan
3. Execute a Transaction Plan

Each step is described below.

# Fetch required data
There are currently two ways of acquiring the data needed to build a transaction plan:
1. Retrieving it from https://fed.network/inflation/SEED
2. Retrieving it from the database of a fully synced [Horizon Node](https://github.com/stellar/docker-stellar-core-horizon) in your local network

In both cases the inflation pool's data is meant to follow this JSON structure:
```json
{
  "inflationdest" : "GCFXD4OBX4TZ5GGBWIXLIJHTU2Z6OWVPYYU44QSKCCU7P2RGFOOHTEST",
  "entries" : [ {
    "balance" : 241000855630,
    "account" : "GDAYAP2TGOR7TH36QQNLBRCLI4K767BCUELUDYUJBFO4L4F3TW2ZLY23"
  }, {
    "balance" : 241000855630,
    "account" : "GCY656DBMIZ4HVUUJHD6CDHWABZUB4DQ6I4LQI23LZ6HJGRAD4CQ5E3L"
  }, {
    "balance" : 241000855630,
    "account" : "GACFVZE2XGMTNGG36FYITB7EQATVLG5BR5TS2UCQ5HDPGZCQKIZU4WJB"
  }, {
    "balance" : 241000855630,
    "account" : "GAF2N6W2NGXV7VLBBYHDGI6RLEXSSBWMD5IA4RQQSZDDEVLAUDF5HRCT"
  }, {
    "balance" : 241000855630,
    "account" : "GCYJSKHLOZDW2UABSZI4RKOAMQR6PLFNXRAIBJO5OD63PFBHVDVPKUEM"
  }, {
    "balance" : 241000855630,
    "account" : "GBOQ2HJNW27SBMZ4EHBZK4ASRTMZY2SOJ26G6RIJLTK5BC3WY6DXO2ZE"
  } ]
}
```
## Main window
1. Retrieve data from Fed.network (uses an http connection to retrieve the json)
1. Retrieve data from Horizon Node (uses a direct database connection)
3. Refresh pool's balance (uses the stellar SDK currently selected network type [TEST/LIVE])
4. Build transaction plan (will only work once data has been retrieved)
5. Status box, green means you're on the TEST network, red means you're LIVE. You will see the sum total of your data here.
![Main window](https://i.imgur.com/ThXQQ4S.png)


# Building a Transaction Plan
The `Transaction Plan` serves as a snapshot point, once generated it will represent a plan of the amount you will pay to each voter, and who receives that money.

# Executing a Transaction Plan

