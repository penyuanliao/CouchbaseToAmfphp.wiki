##環境
```shell
#System Software
Centos 6.6
Couchbase Server	8
Server Hardware	CPU : Intel(R) Xeon(R) CPU E5-2690 v2 @ 3.00GHz
Core : 62
RAM : 64 GB
Bucket Type : membase
RamQuota : 480 GB
RamUsed : 383.78 GB
Couchbase Version	Couchbase Server 3.0.3
Software YCSB 0.2.0
Node	8
Netwrok	Intel Corporation I350 Gigabit Network Connection (rev 01)
Switch	unknown

#Benchmark
- YCSB : v0.2.0
- Workloads
	Write-heavy (50% reads, 50% write)
	Read-only
	Write-only
- Parameters
	Operation Count = 1000000
	Record Count = 1000000
#Couchbase
	- v3.0.3


```

![](https://github.com/penyuanliao/CouchbaseToAmfphp/blob/master/Charts/Nodes-Throughput-YCSB.png)

```shell
workload operation=1000000 size=1k insertproportion=0.9 readproportion=0.1

```

![](https://raw.githubusercontent.com/penyuanliao/CouchbaseToAmfphp/master/Charts/RunTime-YCSB.png)

![](https://github.com/penyuanliao/CouchbaseToAmfphp/blob/master/Charts/Node4-Latency-YCSB.png)
```shell

```
![](https://github.com/penyuanliao/CouchbaseToAmfphp/blob/master/Charts/Server-Node1-Throughput-YCSB.png)
```shell
160k成長百分比: Threds2 -> 50.65%, Threds4 -> 155.89%

```
![](https://github.com/penyuanliao/CouchbaseToAmfphp/blob/master/Charts/Server-Node2-Throughput-YCSB.png)
```shell
160k成長百分比:	Threds2 -> 80.15%, Threds4 -> 184.75%

```
![](https://github.com/penyuanliao/CouchbaseToAmfphp/blob/master/Charts/Server-Node4-Throughput-YCSB.png)
```shell
160k成長百分比:	Threds2 -> 74.10%, Threds4 -> 187.89%

```
![](https://github.com/penyuanliao/CouchbaseToAmfphp/blob/master/Charts/Server-Node8-Throughput-YCSB.png)
```shell
160k成長百分比:	Threds2 -> 106.63%, Threds4 -> 233.93%

```