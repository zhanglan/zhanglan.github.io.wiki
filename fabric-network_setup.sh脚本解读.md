### network_setup.sh脚本解读
安装配置好fabric环境后，通过如下命令可以启动一个简单的fabric网络，并进行了fabric-sample02链码的安装、实例化、执行交易和查询等一系列测试，测试信息会输入到控制台。

    # bash network_setup.sh up
上述脚本中有两步重要的操作

    --生成公私钥、证书、创世块以及通道相关配置文件
    # source generateArtifacts.sh mychannel
    
    --启动fabric网络
    # docker-compose -f docker-compose-cli.yaml up -d
generateArtifacts.sh脚本是官方提供的，它具有如下功能：
- 使用cryptogen工具生成证书，存放在crypto-config文件夹下
- 生成channel相关配置文件，文件存放在channel-artifacts文件夹下
    - genesis.block(创世块)
    - channel.tx(channel相关tx配置)
    - Org1MSPanchors.tx和Org2MSPanchors.tx(锚节点更新相关配置文件)

docker-compose-cli.yaml文件中配置了1个orderer容器，4个peer容器和1个cli容器，并配置了各个容器的环境变量以及目录映射。

其中重要的一步为cli容器在启动过程中执行了如下命令

    # /bin/bash -c './scripts/script.sh mychannel; sleep 10000'
该脚本是针对fabric-sample02链码的自动化测试脚本，具有如下功能：
- 创建channel
- 将个peer节点加入到channel
- 更新锚节点
- 在peer节点安装链码
- 初始化账本
- 查询
- 交易

以下是script.sh脚本的执行过程(去除注释，只列出主要方法的调用)

    ## 该证书是通过generateArtifacts.sh脚本生成
    ORDERER_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem
    createChannel
    joinChannel
    updateAnchorPeers 0
    updateAnchorPeers 2
    installChaincode 0
    installChaincode 2
    instantiateChaincode 2
    chaincodeQuery 0 100
    chaincodeInvoke 0
    installChaincode 3
    chaincodeQuery 3 90

createChannel方法核心代码如下：

    peer channel create -o orderer.example.com:7050 -c mychannel -f ./channel-artifacts/channel.tx --tls true --cafile $ORDERER_CA
joinChannel方法核心代码如下：

    peer channel join -b mychannel.block
updateAnchorPeers方法核心代码如下：

    peer channel update -o orderer.example.com:7050 -c mychannel -f ./channel-artifacts/${CORE_PEER_LOCALMSPID}anchors.tx --tls true --cafile $ORDERER_CA
installChaincode方法核心代码如下：

    peer chaincode install -n mycc -v 1.0 -p github.com/hyperledger/fabric/examples/chaincode/go/chaincode_example02
instantiateChaincode方法核心代码如下：

    peer chaincode instantiate -o orderer.example.com:7050 --tls true --cafile $ORDERER_CA -C mychannel -n mycc -v 1.0 -c '{"Args":["init","a","100","b","200"]}' -P "OR	('Org1MSP.member','Org2MSP.member')"
chaincodeQuery方法核心代码如下：

    chaincode query -C mychannel -n mycc -c '{"Args":["query","a"]}'
chaincodeInvoke方法核心代码如下：

    peer chaincode invoke -o orderer.example.com:7050  --tls true --cafile $ORDERER_CA -C mychannel -n mycc -c '{"Args":["invoke","a","b","10"]}'