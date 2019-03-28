# 配置ATN-chain出块节点

* 生成节点的nodekey
```
bootnode --genkey=nodekey
或者使用ATN钱包生成一个私钥作为nodekey
```

* 配置出块miner的账户keystore

将ATN钱包APP账户中的keystore文件和密码保存到文件signer.json和signer.pass中

* docker 方式启动配置

Dockerfile

```
FROM atnio/atnchaindpos:latest

RUN sed -i 's/dl-cdn.alpinelinux.org/mirrors.ustc.edu.cn/g' /etc/apk/repositories
ADD nodekey /nodekey
ADD signer.json /signer.json
ADD signer.pass /signer.pass

RUN \
    echo '#!/bin/sh' > atnchain.sh && \
    echo 'mkdir -p /root/.ethereum/keystore/ && cp /signer.json /root/.ethereum/keystore/' >> atnchain.sh && \
    echo 'mkdir -p /root/.ethereum/geth/ && cp /nodekey /root/.ethereum/geth/' >> atnchain.sh && \
    echo $'exec atnchain --syncmode "full" --cache 512 --port 4801 --maxpeers 50 --unlock \'9f13860336b546a5678b8ced5a3ce161bd1f2a4f\' --password /signer.pass --mine --targetgaslimit 10000000 --gasprice 1000000000' --rpc --rpcapi "dpos,atn,db,personal,eth,net,web3.txpool,admin" --rpcaddr="0.0.0.0" --rpccorsdomain="*" >> atnchain.sh

ENTRYPOINT ["/bin/sh", "atnchain.sh"]
```
docker-compose.yaml
```
version: '2'
services:
  atmatrixnode:
    build: .
    image: dpos/atmatrixnode
    ports:
      - "4801:4801"
      - "4801:4801/udp"
    volumes:
      - /mnt/data/atnchain/miner:/root/.ethereum
    environment:
      - PORT=4801/tcp
      - TOTAL_PEERS=50
      - LIGHT_PEERS=0
      - STATS_NAME=atmatrixnode
      - MINER_NAME=
      - GAS_TARGET=4.7
      - GAS_PRICE=18
    logging:
      driver: "json-file"
      options:
        max-size: "1g"
        max-file: "10"
    restart: always
```
* 启动
```
docker-compose -p atnchain up -d --build --force-recreate --timeout 60
```

* docker镜像

镜像atnio/atnchaindpos可以直接使用docker库的，也可以本地自己编译：
```
git clone git@github.com:ATNIO/chain-core.git
docker build -f ./Dockerfile -t atnio/atnchaindpos .
```
