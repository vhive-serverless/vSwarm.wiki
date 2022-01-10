1. rent m5.metal node.
2. connect using vs code terminal(the remote plugin makes everything a breeze).
```bash
# clone vhive repo. 
git clone https://github.com/ease-lab/vhive
# clone vswarm repo 
git clone https://github.com/ease-lab/vswarm
cd ~/vhive
./scripts/cloudlab/setup_node.sh stock-only
```
3. open a new tmux terminal and run 
```bash
sudo containerd
```
4. in a new terminal, start the cluster
```bash
cd ~/vhive
./scripts/cloudlab/create_one_node_cluster.sh stock-only
```
6. Generate experiment yamls
```bash
cd ~/vhive
git checkout ubench_yamls
cd examples/benchmarker
# create directory for output yamls
mkdir experiment_yamls
# this will generate yamls for the experiment for the microbenchmarks
go run ./benchmark.go ./knativeTypes.go ./experimentTypes.go -file ./experiment_configs/uBench/<experiment_config>
```
5. export AWS keys
```bash
export AWS_SECRET_KEY="ubwdcusbdon"
export AWS_ACCESS_KEY="dcdscs"
export AWS_ELASTICACHE_URL="jn3297gu.cache.amazonaws.com:6379"
```
7. measure latencies
```bash
cd ~/vhive
git checkout ubench_yamls
cd examples/benchmarker
./bench.sh experiment_yamls #no forward slash
```
7. the latencies will be saved in lat.csv of the respective folder in `experiment_yamls` folder