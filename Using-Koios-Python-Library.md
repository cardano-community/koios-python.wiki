# Features


## Network
Get the tip info about the latest block seen by chain:
```python
import koios-python

# Default Koios Endpoint
kp = koios_python.URLs() # We need to create an instance of the class URLs. Here is where you can add Testnet or your custom endpoint

kp.get_tip()
```
Output:
```

``` 
## Genesis Info
Get the Genesis parameters used to start specific era on chain:
```python
import koios-python

# Default Koios Endpoint
kp = koios_python.URLs() # We need to create an instance of the class URLs. Here is where you can add Testnet or your custom endpoint

kp.get_genesis()
```
Output:
```

``` 

## Historical Tokenomic Statistics
Get the circulating utxo, treasury, rewards, supply and reserves in lovelace for specified epoch, all epochs if empty.

```python
import koios-python

# Default Koios Endpoint
kp = koios_python.URLs() # We need to create an instance of the class URLs. Here is where you can add Testnet or your custom endpoint

kp.get_totals(373)
```
Output:
```

``` 