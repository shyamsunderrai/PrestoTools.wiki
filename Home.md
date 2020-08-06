Welcome to the PrestoTools wiki!

#!/usr/bin/python
import requests, sys, json
from datetime import datetime
from urllib3.exceptions import InsecureRequestWarning
requests.packages.urllib3.disable_warnings(category=InsecureRequestWarning)
def getqueryjson(query_id):
   ## Payload variable "payload" to retrieve json response from CURL on Presto master
   baseurl = "https://coordinator:7778/v1/query/"
   queryurl = baseurl + query_id
   r = requests.get(url=queryurl, auth=('user','password'), verify=False)
   return r.json()
def parsejson(input):
   status = input['queryStats']
   executionTime = status['executionTime']
   totalMemory = status['peakTotalMemoryReservation']
   totalCpuTime = status['totalCpuTime']
   summary = ("Execution Time: ", executionTime, "Total Memory: ", totalMemory, "Total CPU Time: ", totalCpuTime)
   return summary
input = getqueryjson(sys.argv[1])
result = parsejson(input)
#print (input)
print (result)