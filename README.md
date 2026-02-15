# my-first-project
import datetime

years = int(input("Travel how many years into future? "))

now = datetime.datetime.now()
future = now.replace(year=now.year + years)

print("You arrived at:", future)
