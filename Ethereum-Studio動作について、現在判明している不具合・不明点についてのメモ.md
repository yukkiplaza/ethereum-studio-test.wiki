【調査中】①

上部ツールバーの「Run All(またはActive) Contract」を選択して実行しようとすると、下記のエラーが出てコントラクト実行されない。
```
Starting sandbox
Could not start sandbox: Sandbox is not available
```

→Sandboxへの接続が不良？

→Chromeのデベロッパーツールにて、下記のログが出ることを確認　　
```
OPTIONS http://ethstudio.japaneast.cloudapp.azure.com:8555/sandbox/ net::ERR_CONNECTION_REFUSED
```

【調査中】②

プロジェクトのREADMEに記載のある
```
$ gulp test
```
を実行すると、下記のエラーが出る（*.solのコンパイルにはうまくいっているようだが。。。）
```
root@a4fad00e8409:~/workspace/example-project# gulp test
[20:45:10] Using gulpfile ~/workspace/example-project/gulpfile.js
[20:45:10] Starting 'test'...


  [contract.sol] Contracts Testing
Using solc version: 0.4.2
Compiling files: ["std.sol"]
Comilation Success

Compiling files: ["_pre/name_reg.sol"]
Comilation Success

Sandbox is listening at http://:::8554
/root/workspace/example-project/node_modules/ethereum-sandbox/node_modules/solc/soljson.js:1
(function (exports, require, module, __filename, __dirname) { var Module;if(!Module)Module=(typeof Module!=="undefined"?Module:null)||{};var moduleOverrides={};for(var key in Module){if(Module.hasOwnProperty(key)){moduleOverrides[key]=Module[key]}}var ENVIRONMENT_IS_WEB=typeof window==="object";var ENVIRONMENT_IS_WORKER=typeof importScripts==="function";var ENVIRONMENT_IS_NODE=typeof process==="object"&&typeof require==="function"&&!ENVIRONMENT_IS_WEB&&!ENVIRONMENT_IS_WORKER;var ENVIRONMENT_IS_SHELL=!ENVIRONMENT_IS_WEB&&!ENVIRONMENT_IS_NODE&&!ENVIRONMENT_IS_WORKER;if(ENVIRONMENT_IS_NODE){if(!Module["print"])Module["print"]=function print(x){process["stdout"].write(x+"\n")};if(!Module["printErr"])Module["printErr"]=function printErr(x){process["stderr"].write(x+"\n")};var nodeFS=require("fs");var nodePath=require("path");Module["read"]=function read(filename,binary){filename=nodePath["normalize"](filename);var ret=no

TypeError: Cannot read property '0' of undefined
    at /root/workspace/example-project/node_modules/ethereum-sandbox/sandbox/sandbox.js:322:49
    at arrayEach (/root/workspace/example-project/node_modules/ethereum-sandbox/node_modules/lodash/index.js:1289:13)
    at Function.<anonymous> (/root/workspace/example-project/node_modules/ethereum-sandbox/node_modules/lodash/index.js:3345:13)
    at /root/workspace/example-project/node_modules/ethereum-sandbox/sandbox/sandbox.js:320:7
    at /root/workspace/example-project/node_modules/async/lib/async.js:726:13
    at /root/workspace/example-project/node_modules/async/lib/async.js:52:16
    at /root/workspace/example-project/node_modules/async/lib/async.js:269:32
    at /root/workspace/example-project/node_modules/async/lib/async.js:44:16
    at /root/workspace/example-project/node_modules/async/lib/async.js:723:17
    at /root/workspace/example-project/node_modules/async/lib/async.js:167:37
    1) Deploy Contract
    2) Prints string
    3) "after all" hook


  0 passing (1m)
  3 failing

  1) [contract.sol] Contracts Testing Deploy Contract:
     Error: timeout of 60000ms exceeded. Ensure the done() callback is being called in this test.


  2) [contract.sol] Contracts Testing Prints string:
     TypeError: Cannot read property 'test' of undefined
      at test/contract_test.js:27:21
      at Context.<anonymous> (node_modules/ethereum-sandbox-workbench/workbench.js:34:18)

  3) [contract.sol] Contracts Testing "after all" hook:
     Error: connect ECONNREFUSED 127.0.0.1:8554
      at Object._errnoException (util.js:1022:11)
      at _exceptionWithHostPort (util.js:1044:20)
      at TCPConnectWrap.afterConnect [as oncomplete] (net.js:1198:14)

[20:46:27] 'test' errored after 1.27 min
[20:46:27] Error in plugin 'gulp-mocha'
Message:
    3 tests failed.
```

→現在インストールされているパッケージは、下記の通り。package.jsonに記載のあるパッケージは全てインストールできている
```
root@a4fad00e8409:~/workspace/example-project# npm list --depth=0
ethereum-js-sample@1.0.0 /root/workspace/example-project
+-- async@1.5.2
+-- browserify@13.3.0
+-- ethereum-sandbox-helper@1.0.0-beta6
+-- ethereum-sandbox-workbench@1.0.0-beta11
+-- ethereumjs-tx@1.3.4
+-- gulp@3.9.1
+-- gulp-mocha@2.2.0
+-- mocha@2.5.3
+-- vinyl-source-stream@1.1.2
+-- watchify@3.11.0
`-- web3@0.17.0-alpha
```
