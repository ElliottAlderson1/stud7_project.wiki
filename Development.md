How to/Commands

at prompt:
# mkdir
# cd venv/
# python3 -m venv basic_api_calls
# cd basic_api_calls
# source bin/activate
# pip install --upgrade pip
# pip install requests
# nano coinbase.py
    import requests
    import urllib3
    import json
    urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
    METHOD = 'GET'
    API_URL = 'https://api.coinbase.com/v2/currency'
    HEADER = {
        'Accept': 'application/json',s

        'Content-type':  'application/json'
}

currencies_result = requests.request(method=METHOD, url=API_URL, heade=HEADERS, verify=False)