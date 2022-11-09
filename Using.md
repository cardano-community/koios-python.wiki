# Features


## Network
Get the tip info about the latest block seen by chain:
```python
import koios-python as kp

kp.get_tip()
```
Output:
```

``` 
## Genesis Info
Get the Genesis parameters used to start specific era on chain:
```python
import koios-python as kp

kp.get_genesis()
```
Output:
```

``` 

## Historical Tokenomic Statistics
Get the circulating utxo, treasury, rewards, supply and reserves in lovelace for specified epoch, all epochs if empty.

```python
import koios-python as kp

kp.get_totals(373)
```
Output:
```

``` 