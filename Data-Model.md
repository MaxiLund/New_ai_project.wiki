{
    "Tables": [
        {
            "TableName": "Windpark",
            "PrimaryKey": "WindparkID",
            "Fields": [
                {
                    "FieldName": "WindparkName",
                    "FieldType": "CharField",
                    "MaxLength": 200,
                    "IsNull": false
                },
                {
                    "FieldName": "Location",
                    "FieldType": "CharField",
                    "MaxLength": 200,
                    "IsNull": false
                }
            ]
        },
        {
            "TableName": "FinancialData",
            "PrimaryKey": "DataID",
            "ForeignKey": {
                "Key": "WindparkID",
                "Reference": "Windpark"
            },
            "Fields": [
                {
                    "FieldName": "Quarter",
                    "FieldType": "IntegerField",
                    "IsNull": false
                },
                {
                    "FieldName": "Revenue",
                    "FieldType": "DecimalField",
                    "IsNull": false
                },
                {
                    "FieldName": "Cost",
                    "FieldType": "DecimalField",
                    "IsNull": false
                },
                {
                    "FieldName": "Profit",
                    "FieldType": "DecimalField",
                    "IsNull": false
                }
            ]
        },
        {
            "TableName": "Report",
            "PrimaryKey": "ReportID",
            "ForeignKey": {
                "Key": "DataID",
                "Reference": "FinancialData"
            },
            "Fields": [
                {
                    "FieldName": "ReportType",
                    "FieldType": "CharField",
                    "MaxLength": 200,
                    "IsNull": false
                },
                {
                    "FieldName": "GeneratedDate",
                    "FieldType": "DateTimeField",
                    "IsNull": false
                }
            ]
        },
        {
            "TableName": "Forecast",
            "PrimaryKey": "ForecastID",
            "ForeignKey": {
                "Key": "DataID",
                "Reference": "FinancialData"
            },
            "Fields": [
                {
                    "FieldName": "ForecastPeriod",
                    "FieldType": "IntegerField",
                    "IsNull": false
                },
                {
                    "FieldName": "ForecastRevenue",
                    "FieldType": "DecimalField",
                    "IsNull": false
                },
                {
                    "FieldName": "ForecastCost",
                    "FieldType": "DecimalField",
                    "IsNull": false
                },
                {
                    "FieldName": "ForecastProfit",
                    "FieldType": "DecimalField",
                    "IsNull": false
                }
            ]
        },
        {
            "TableName": "User",
            "PrimaryKey": "UserID",
            "Fields": [
                {
                    "FieldName": "Username",
                    "FieldType": "CharField",
                    "MaxLength": 200,
                    "IsNull": false
                },
                {
                    "FieldName": "Password",
                    "FieldType": "CharField",
                    "MaxLength": 200,
                    "IsNull": false
                },
                {
                    "FieldName": "Role",
                    "FieldType": "CharField",
                    "MaxLength": 200,
                    "IsNull": false
                }
            ]
        },
        {
            "TableName": "ActivityLog",
            "PrimaryKey": "LogID",
            "ForeignKey": {
                "Key": "UserID",
                "Reference": "User"
            },
            "Fields": [
                {
                    "FieldName": "Activity",
                    "FieldType": "CharField",
                    "MaxLength": 200,
                    "IsNull": false
                },
                {
                    "FieldName": "ActivityDate",
                    "FieldType": "DateTimeField",
                    "IsNull": false
                }
            ]
        }
    ]
}