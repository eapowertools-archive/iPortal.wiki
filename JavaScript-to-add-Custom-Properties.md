    var qrsInteract = require('qrs-interact');

    var config = {
        hostname: "192.168.228.129",
        localCertPath: '/Users/eps/Desktop/certs'
    }

    var qrsInteractInstance = new qrsInteract(config);

    var AppLevelMgmt = {
        "name": "AppLevelMgmt",
        "valueType": "Text",
        "choiceValues": ["Executive", "HR", "PCI"],
        "objectTypes": ["App", "User"]
    };

    var DataConnectionType = {
        "name": "DataConnectionType",
        "valueType": "Text",
        "choiceValues": ["Admin", "Folder", "MS Access", "ODBC", "Oracle", "PowerToolQVD", "QVD", "SQL Server"],
        "objectTypes": ["DataConnection"]
    };

    var ManagedMasterItems = {
        "name": "ManagedMasterItems",
        "valueType": "Text",
        "choiceValues": ["Customer Service", "Finance", "Marketing", "Sales"],
        "objectTypes": ["App"]
    };

    var QlikGroup = {
        "name": "QlikGroup",
        "valueType": "Text",
        "choiceValues": ["Finance", "IT", "Marketing", "QlikAdmin", "Sales"],
        "objectTypes": ["App", "DataConnection", "ReloadTask", "Stream"]
    };

    var TeamAdmin = {
        "name": "TeamAdmin",
        "valueType": "Text",
        "choiceValues": ["Finance", "IT", "Marketing", "Sales"],
        "objectTypes": ["User"]
    };


    var newBody = JSON.parse(JSON.stringify(AppLevelMgmt));
    qrsInteractInstance.Post("custompropertydefinition", newBody, "json")
        .then(function (result) {
            console.log(result.body);
        })
        .catch(function (error) {
            console.error(error);
        });

    var newBody = JSON.parse(JSON.stringify(DataConnectionType));
    qrsInteractInstance.Post("custompropertydefinition", newBody, "json")
        .then(function (result) {
            console.log(result.body);
        })
        .catch(function (error) {
            console.error(error);
        });

    var newBody = JSON.parse(JSON.stringify(ManagedMasterItems));
    qrsInteractInstance.Post("custompropertydefinition", newBody, "json")
        .then(function (result) {
            console.log(result.body);
        })
        .catch(function (error) {
            console.error(error);
        });

    var newBody = JSON.parse(JSON.stringify(QlikGroup));
    qrsInteractInstance.Post("custompropertydefinition", newBody, "json")
        .then(function (result) {
            console.log(result.body);
        })
        .catch(function (error) {
            console.error(error);
        });

    var newBody = JSON.parse(JSON.stringify(TeamAdmin));
    qrsInteractInstance.Post("custompropertydefinition", newBody, "json")
        .then(function (result) {
            console.log(result.body);
        })
        .catch(function (error) {
            console.error(error);
        });