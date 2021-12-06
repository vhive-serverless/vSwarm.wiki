1. rent m5.metal node.
2. connect using vs code terminal(the remote plugin makes everything a breeze).
```bash
# clone vhive repo. 
git clone https://github.com/ease-lab/vhive
# clone vswarm repo 
git clone https://ease-lab/ease-labvswarm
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
./scripts/setup_zipkin.sh
```
5. in a new terminal, expose the zipkin port.
```bash
istioctl dashboard zipkin
```
6. Deploy the workload
```bash
cd ~/vswarm
export AWS_SECRET_KEY=RN4zC0xH1YNf/VQN8WKM1H62RQpP9MSL65BbCwyi
export AWS_ACCESS_KEY=AKIAVGEGVPLSLC26V7XH
export AWS_ELASTICACHE_URL=test1.0vgvbw.0001.usw1.cache.amazonaws.com:6379
./tools/kn_deploy.sh ./benchmarks/[benchmark]/knative_yamls/ec/service-*
```
7. Benchmark and view logs
```bash
cd ~/vhive
git checkout ubench_yamls
cd examples/benchmarker
go run invoke.go -endpoint [streaming|driver].default.192.168.1.240.sslip.io -port 80 -sampleSize 1 -trace true -zipkin http://zipkin.istio-system.svc.cluster.local:9411/api/v2/spans
```
vscode will promt to open the browser. open and view traces.