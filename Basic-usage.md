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

#### Example (quotes are optional, use it when typing special formats)

```
python3 phoneinfoga.py -n "(+42) 837544833"
```

#### Output is buggy in your terminal ? Disable colors

```
python3 phoneinfoga.py -n "+42837544833" --no-ansi
```

#### Check several numbers at once and send results to a file

```
python3 phoneinfoga.py -i numbers.txt -o results.txt
```

Input file must contain one phone number per line. Invalid numbers will be skipped.

Note: `--osint` is not compatible with `--output` option.

#### Use all scanners and run OSINT reconnaissance

```
python3 phoneinfoga.py -n +42837544833 -s all --osint
```

## Available scanners

Use `any` to disable this feature. Default value: `all`

- numverify
- ovh


Example : check for a number range on OVH :

```
python3 phoneinfoga.py -n +42837544833 -s ovh
```