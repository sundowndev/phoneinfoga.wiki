```
$ python3 phoneinfoga.py -h

    ___ _                       _____        __                   
   / _ \ |__   ___  _ __   ___  \_   \_ __  / _| ___   __ _  __ _ 
  / /_)/ '_ \ / _ \| '_ \ / _ \  / /\/ '_ \| |_ / _ \ / _` |/ _` |
 / ___/| | | | (_) | | | |  __/\/ /_ | | | |  _| (_) | (_| | (_| |
 \/    |_| |_|\___/|_| |_|\___\____/ |_| |_|_|  \___/ \__, |\__,_|
                                                      |___/       
 PhoneInfoga Ver. v1.0.0-rc3
 Coded by Sundowndev


usage: phoneinfoga.py -n <number> [options]
       phoneinfoga.py -i <input> [options]

Advanced information gathering tool for phone numbers
(https://github.com/sundowndev/PhoneInfoga) version v1.1.2-rc1

optional arguments:
  -h, --help            show this help message and exit
  -n number, --number number
                        The phone number to scan (E164 or international
                        format)
  -i input_file, --input input_file
                        Phone number list to scan (one per line)
  -o output_file, --output output_file
                        Output to save scan results
  -s scanner, --scanner scanner
                        The scanner to use
  --osint               Use OSINT reconnaissance
  -u, --update          Update the project
  --no-ansi             Disable colored output
```

### Basic scan (quotes are optional, use it when typing special formats)

```
python3 phoneinfoga.py -n "(+42) 837544833"
```

Country code and minus signs will be escaped so typing US-based numbers becomes easier : 

```
python3 phoneinfoga.py -n "+1 555-444-3333"
```

Note that the country code is essential. You don't know which country code to use ? [Find it here](https://www.countrycode.org/)

### Output is buggy in your terminal ? Disable colors

```
python3 phoneinfoga.py -n "+42837544833" --no-ansi
```

### Output file

Check several numbers at once and send results to a file.

```
python3 phoneinfoga.py -i numbers.txt -o results.txt
```

Input file must contain one phone number per line. Invalid numbers will be skipped.

Note: At the moment, `--output` is not compatible with `--osint` option. [See this issue](https://github.com/sundowndev/PhoneInfoga/issues/1)

### Deep scan

Use all scanners and run OSINT reconnaissance.

```
python3 phoneinfoga.py -n +42837544833 -s all --osint
```

OSINT reconnaissance is the [footprinting](https://en.wikipedia.org/wiki/Footprinting) feature using Google search engine and [Google Dorks](https://en.wikipedia.org/wiki/Google_hacking). The name of this feature can be confusing, the whole tool is using OSINT reconnaissance, as soon as you run a scanner. But the `--osint` option is about phone number footprints.

## Available scanners

Use `any` to disable this feature. Default value: `all`

- numverify
- ovh

**Numverify** provide standard but useful informations such as number's country code, location, line type and carrier.

**OVH** is, besides being a web and cloud hosting company, a telecom provider with several VoIP numbers in the Europe. Thanks to their API-key free [REST API](https://api.ovh.com/), we are able to tell if a number is owned by OVH Telecom or not.

#### Examples

Check for a number range on OVH :

```
python3 phoneinfoga.py -n "+33 01 88 33 40 32" -s ovh
```

Output : 

```
[!] ---- Fetching informations for 330188334032 ---- [!]
[-] Running local scan...
[+] International format: +33 1 88 33 40 32
[+] Local format: 0188334032
[+] Country found: France (+33)
[+] City/Area: France
[+] Carrier: 
[+] Timezone: Europe/Paris
[-] The number is valid and possible.
[-] Running OVH scan...
[-] 1 result found in OVH database
[+] Number range: 018833xxxx
[+] City: Paris
[+] Zip code: 
[-] Continue scanning ? (y/N)
```