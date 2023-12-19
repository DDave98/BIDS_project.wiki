[Create Dates](https://github.com/DDave98/BIDS_project/blob/main/Scripts/create_dates.py)
Helper function to create dates to be filled into dim_dates.

## Generate Date Range
Generates date range in given range\
**`generate_date_range(start_date, end_date)`**\
`@start_date` - taken from config\
`@end_date` - taken from config

## Parse Date Range for DWH import
Parse date range into YMD format and split to Y, M, D\
**`create_dataframe(start_date_str, end_date_str)`**\
`@start_date` - taken from config\
`@end_date` - taken from config