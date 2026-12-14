# Find DNS Lookups being done
## On Linux or macOS :
### With `tcpdump`
```shell
sudo tcpdump -nl dst port 53 | awk '/\sA/{print$(NF-1)}'
```
### With `termshark`
```shell
sudo termshark -f "dst port 53"
```

## On Windows :
### With `pktmon`
```shell
pktmon filter add DNS -p 53
pktmon start --etw -m real-time
```

### With `tshark`
```shell
sudo tshark -n -l -f "dst port 53" | ? { $_ -match "\sA" } | % { ($_ -split '\s+')[-2] }
```
