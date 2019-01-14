```
usage: phoneinfoga.py -n <number> [options]

Advanced information gathering tool for phone numbers
(https://github.com/sundowndev/PhoneInfoga)

optional arguments:
  -h, --help            show this help message and exit
  -n number, --number number
                        The phone number to scan (E164 or International
                        format)
  -i input_file, --input input_file
                        Phone number list to scan (one per line)
  -o output_file, --output output_file
                        Output to save scan results
  -s scanner, --scanner scanner (any to skip, default: all)
                        The scanner to use
  --osint               Use OSINT reconnaissance
  -u, --update          Update the tool & databases
```

Example (quotes are optional, use it when typing special formats) :

```
python3 phoneinfoga.py -n "(+42) 837544833"
```

Check for a number range on OVH :

```
python3 phoneinfoga.py -n +42837544833 -s ovh
```

Check several numbers at once :

```
python3 phoneinfoga.py -i numbers.txt -o results.txt
```

**Note: `--osint` is not compatible with `--output` option.**

Use all scanners and run OSINT reconnaissance :

```
python3 phoneinfoga.py -n +42837544833 -s all --osint
```

## Available scanners

Use `any` to disable this feature. Default value: `all`

- numverify
- ovh
