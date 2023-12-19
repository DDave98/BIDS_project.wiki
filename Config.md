[config](https://github.com/DDave98/BIDS_project/blob/main/Scripts/config.py) contains basic setup for project.

## Setup of necessary attributes
`gcs_bucket_name = <name_of_bucket_for_storing_csv>`\
`dataset_name = <dataset_containing_tables>`

## Table references for tables filled from backend
`date_dim_table = <table_name>`\
`ticker_dim_table = <table_name>`\
`stock_fact_table = <table_name>`

## List of tickers
`tickers = []`

`start_date = <data_since>`\
`end_date = <data_till>`

## Helper functions
**`write_append()`** - force APPEND mode for data > table\
`@autodetect = True`\
`@write_disposition = WRITE_APPEND`

