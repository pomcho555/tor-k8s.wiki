Refer to [here](https://docs.aws.amazon.com/ja_jp/eks/latest/userguide/getting-started-eksctl.html)

```
brew install weaveworks/tap/eksctl
```

```
eksctl create cluster \
 --region us-west-2 \
 --name tor-proxy-cluster-v1 \
 --version 1.18 \
 --fargate
```

https://docs.aws.amazon.com/ja_jp/eks/latest/userguide/create-cluster.html

```
eksctl create fargateprofile --cluster tor-proxy-cluster-v1 --name tor-proxy-fargate-profile --namespace tor-proxy-system
```