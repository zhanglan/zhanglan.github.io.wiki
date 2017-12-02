#### 编写一个链码helloworld
在fabric-samples/chaincode目录下新建testcc目录，在testcc目录下新建helloworld.go文件。

导入依赖包，声明一个全局结构体
```go
package main

import (
	"fmt"
	"github.com/hyperledger/fabric/core/chaincode/shim"
	"github.com/hyperledger/fabric/protos/peer"
)

type SimpleAsset struct {

}
```
链码程序主要实现了两个方法**Init**和**Invoke**，这两个方法的实现主要基于**shim.ChaincodeStubInterface**接口的两个方法：**PutState**和**GetState**。下面是Init方法的实现：
```go
func (t *SimpleAsset) Init(stub shim.ChaincodeStubInterface) peer.Response{
	args := stub.GetStringArgs()
	if len(args) != 4 {
		return shim.Error("Incorrect arguments. Expecting tow keys and two values")
	}
	err := stub.PutState(args[0],[]byte(args[1]))
	if err != nil {
		return shim.Error(fmt.Sprintf("Failed to create asset: %s", args[0]))
	}
	err1 := stub.PutState(args[2], []byte(args[3]))
	if err1 != nil {
		return shim.Error(fmt.Sprintf("Failed to create asset: %s", args[2]))
	}
	return shim.Success(nil)
}
```
> 在instantiate chaincode时会调用Init方法，并传入4个参数，假设参数为["a","100","b","200"],上面代码的主要逻辑就是将a，100和b，200作为两个键值对，通过stub.PutState方法传入或写入kv数据库中

接下来是Invoke方法的实现：
```go
func (t *SimpleAsset) Invoke(stub shim.ChaincodeStubInterface) peer.Response {
	fn, args := stub.GetFunctionAndParameters()

	var result string
	var err error
	if fn == "set" {
		result, err = set(stub, args)
	}else{
		result, err = get(stub, args)
	}
	if err != nil {
		return shim.Error(err.Error())
	}
	return shim.Success([]byte(result))
}
```
> Invoke方法中首先通过GetFunctionAndParameters方法获取方法名fn和参数数组args，本链码中fn可能为set或get，fn为set则调用set方法，否则调用get方法。set和get方法均为自己实现的业务逻辑。

下面是set方法和get方法的实现：
```go
func set(stub shim.ChaincodeStubInterface, args[] string)(string, error){
	if len(args) != 2 {
		return "",fmt.Errorf("Incorrect arguments. Expecting a key and a value")
	}
	err := stub.PutState(args[0], []byte(args[1]))
	if err != nil {
		return "",fmt.Errorf("Failed to set asset: %s", args[0])
	}
	return args[1], nil
}

func get(stub shim.ChaincodeStubInterface, args[] string) (string,error) {
	if len(args) != 1 {
		return "",fmt.Errorf("Incorrect arguments. Expecting a key")
	}
	value, err := stub.GetState(args[0])
	if err != nil {
		return "",fmt.Errorf("Failed to get asset: %s with error: %s", args[0], err)
	}
	if value == nil {
		return "", fmt.Errorf("Asset not found: %s", args[0])
	}
	return string(value),nil
}
```
> set方法接收stub和args两个参数，args参数如：["a","1000"],会通过stub.PutState方法写入kv数据库；get方法接收stub和args两个参数，args参数如：["a"],会通过stub.GetState方法从kv数据库中取出key为a的值。

最后我们需要编写一个调用shim.Start函数的main函数：
```go
func main()  {
	if err := shim.Start(new(SimpleAsset)); err != nil{
		fmt.Printf("Error starting SimpleAsset chaincode: %s", err)
	}
}
```
至此一个完整的链码程序就完成了，以下是完整的代码：
```go
package main

import (
	"fmt"
	"github.com/hyperledger/fabric/core/chaincode/shim"
	"github.com/hyperledger/fabric/protos/peer"
)

type SimpleAsset struct {

}

func (t *SimpleAsset) Init(stub shim.ChaincodeStubInterface) peer.Response{
	args := stub.GetStringArgs()
	if len(args) != 4 {
		return shim.Error("Incorrect arguments. Expecting tow keys and two values")
	}
	err := stub.PutState(args[0],[]byte(args[1]))
	if err != nil {
		return shim.Error(fmt.Sprintf("Failed to create asset: %s", args[0]))
	}
	err1 := stub.PutState(args[2], []byte(args[3]))
	if err1 != nil {
		return shim.Error(fmt.Sprintf("Failed to create asset: %s", args[2]))
	}
	return shim.Success(nil)
}

func (t *SimpleAsset) Invoke(stub shim.ChaincodeStubInterface) peer.Response {
	fn, args := stub.GetFunctionAndParameters()

	var result string
	var err error
	if fn == "set" {
		result, err = set(stub, args)
	}else{
		result, err = get(stub, args)
	}
	if err != nil {
		return shim.Error(err.Error())
	}
	return shim.Success([]byte(result))
}

func set(stub shim.ChaincodeStubInterface, args[] string)(string, error){
	if len(args) != 2 {
		return "",fmt.Errorf("Incorrect arguments. Expecting a key and a value")
	}
	err := stub.PutState(args[0], []byte(args[1]))
	if err != nil {
		return "",fmt.Errorf("Failed to set asset: %s", args[0])
	}
	return args[1], nil
}

func get(stub shim.ChaincodeStubInterface, args[] string) (string,error) {
	if len(args) != 1 {
		return "",fmt.Errorf("Incorrect arguments. Expecting a key")
	}
	value, err := stub.GetState(args[0])
	if err != nil {
		return "",fmt.Errorf("Failed to get asset: %s with error: %s", args[0], err)
	}
	if value == nil {
		return "", fmt.Errorf("Asset not found: %s", args[0])
	}
	return string(value),nil
}

func main()  {
	if err := shim.Start(new(SimpleAsset)); err != nil{
		fmt.Printf("Error starting SimpleAsset chaincode: %s", err)
	}
}
```
#### 使用开发者模式进行测试
进入fabric-samples/chaincode-docker-devmode目录
```shell
# cd /opt/gopath/src/fabric-samples/chaincode-docker-devmode
```
执行启动fabric网络的命令：
```shell
# docker-compose -f docker-compose-simple.yaml up -d
```
进入chaincode容器,并编译helloworld.go
```shell
# docker exec -it chaincode bash
# cd testcc
# go build
```
编译成功后testcc目录下会增加一个testcc文件，继续执行如下命令运行链码
```shell
# CORE_PEER_ADDRESS=peer:7051 CORE_CHAINCODE_ID_NAME=mycc:0 ./testcc
```
从新启动一个终端，进入到chaincode-docker-devmode目录，执行以下命令进入cli容器
```shell
# docker exec -it cli bash
```
执行以下命令，安装链码并初始化账户
```shell
# cd ../
# peer chaincode install -p chaincodedev/chaincode/testcc -n mycc -v 0
# peer chaincode instantiate -n mycc -v 0 -c '{"Args":["a","100","b","200"]}' -C myc
```
执行以下调用，可以将a的值变为20
```shell
# peer chaincode invoke -n mycc -c '{"Args":["set", "a", "20"]}' -C myc
```
执行以下调用，可以查询a的值
```shell
# peer chaincode query -n mycc -c '{"Args":["query","a"]}' -C myc
```
