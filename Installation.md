### With Git

To install PhoneInfoga, you'll need to download source code then install dependencies.

Requirements : 

- Python 3
- Pip 3

Clone the repository : 

```shell
git clone https://github.com/sundowndev/PhoneInfoga
cd PhoneInfoga/
```

Install requirements : 

```shell
python3 -m pip install -r requirements.txt
```

Create the config file : 

```shell
cp config.example.py config.py 
```

To ensure everything works, use the `-v` option to show the version : 

```shell
python3 phoneinfoga.py -v
```

### With Docker (`develop` branch)

#### Build

```bash
docker build --rm=true -t phoneinfoga/latest .
```

#### Usage

```bash
docker run --rm -it phoneinfoga/latest -n <number> [OPTIONS]
```