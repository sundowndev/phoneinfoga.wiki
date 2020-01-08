# This section is under active development

#### `.localScan(InputNumber: string)`

Run local scan on phone number using [phonenumber python library](https://github.com/daviddrysdale/python-phonenumbers).

~~~python3
import phoneinfoga

number = '+1 555-444-3333'

# By specifying print option, it will directly print results to sdtout
numberScan = phoneinfoga.localScan(number, print=False)
~~~