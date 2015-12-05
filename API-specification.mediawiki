`#%RAML 0.8`
`title:Medical Advisor`
`protocols: [ HTTP, HTTPS ]`
`mediaType: application/json`
`version: 1.0`
  
`/location:`
  `get:`
    `description:GET list of details regarding location`
    `responses:`
      `200:`
        `body:`
          `application/json:`
            `example:`
            `{`
             `"results" : [`
                `{`
                   `"address_components" : [`
                      `{`
                         `"long_name" : "Texas",`
                         `"short_name" : "TX",`
                         `"types" : [ "administrative_area_level_1", "political" ]`
                      `},`
                      `{`
                         `"long_name" : "United States",`
                         `"short_name" : "US",`
                         `"types" : [ "country", "political" ]`
                      `}`
                   `],`
                   `"formatted_address" : "Texas, USA",`
                   `"geometry" : {`
                      `"bounds" : {`
                         `"northeast" : {`
                            `"lat" : 36.5007041,`
                            `"lng" : -93.5080389`
                         `},`
                         `"southwest" : {`
                            `"lat" : 25.8371638,`
                            `"lng" : -106.6456461`
                         `}`
                      `},`
                      `"location" : {`
                         `"lat" : 31.9685988,`
                         `"lng" : -99.9018131`
                      `},`
                      `"location_type" : "APPROXIMATE",`
                      `"viewport" : {`
                         `"northeast" : {`
                            `"lat" : 36.5015087,`
                            `"lng" : -93.5080389`
                         `},`
                         `"southwest" : {`
                            `"lat" : 25.8371638,`
                            `"lng" : -106.6456461`
                         `}`
                      `}`
                   `},`
                   `"partial_match" : true,`
                   `"place_id" : "ChIJSTKCCzZwQIYRPN4IGI8c6xY",`
                   `"types" : [ "administrative_area_level_1", "political" ]`
                `}`
             `],`
             `"status" : "OK"`
            `}`
      `204:`
        `body:`
          `application/json:`
            `example:`
              `{`
                 `"results" : [],`
                 `"status" : "ZERO_RESULTS"`
              `}`
`/condition:              `
  `/{city}/{country}/{season}:`
    `get:`
      `description: GET medical details within city and country`
      `responses:`
        `200:`
          `body:`
            `application/json:`
              `example:`
                `{`
                  `"disease" : "Cancer",`
                  `"disease_cause" : "Cancer is caused by changes (mutations) to the DNA within cells. The DNA inside a cell is packaged into a large number of individual genes, each of which contains a set of instructions telling the cell what functions to perform, as well as how to grow and divide. Errors in the instructions can cause the cell to stop its normal function and may allow a cell to become cancerous.",`
                  `"disease_treatment" : [ "Surgery", "Radiation Therapy", "Chemotherapy", "Immunotherapy", "Stem Cell Transplant", "Hormone Therapy" ],`
                  `"disease_types" : ["Bone Cancer", "Breast Cancer", "Colon Cancer"],`
                  `"allergies" : ["dust", "animals", "mold"],`
                  `"allergies_symptoms" : ["Coughing", "Dark circles under the eyes", "Itchy eyes and nose", "Runny nose", "Sneezing", "Watery eyes"],`
                  `"allergies_treatment" : ["Antihistamines", "Decongestants", "Allergy shots"],`
                  `"common_diseases" : ["Acne", "Obesity", "Back Pain", "Anxiety", "Autism"]`
                `}`
    `post:`
      `description: Updates DB with date when was added the treatment`
      `responses:`
        `201:`
          `description: userID (FK), disease_name, date_of_treatment are inserted into DB`
`/notifications:`
  `/{userID}:`
    `get:`
      `description: GETs userID and searches if the date when the treatment was added is modified.`
      `responses:`
        `200:`
          `description: if the date is modified, the user is notified about this`
        `204:`
          `description: the API is not sending any notification to user`