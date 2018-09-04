## Android API list

return value PAEW_RET_SUCCESS function success

error code and other value ref
[https://github.com/extropiescom/bladeX/wiki/Error-Code](https://github.com/extropiescom/bladeX/wiki/Error-Code)

## com.extropies.common.MiddlewareInterface

### 1.String getReturnString(final int retValue)

convert return value int type to string	

input：int type return value，PAEW_RET_XXX

### 2.int getDeviceList(Object activity, String strFilter, int scanTimeout, Object enumCallback, String[] devNames, int[] devCount)

get device list

activity	Object	input：Activity object to connect the device

strFilter	String	input：string for BLE device enum, format device_name[####device_address], device_name could be part of full string, device_address is the mac address

scanTimeout	int	input：BLE enum timeout value，ms

enumCallback	Object	input：BLE enum call back，triggerd when found one device. callback type：com.extropies.common.CommonUtility.enumCallback

devNames	String[]	output：input data array length = PAEW_MAX_DEV_COUNT，output: device name array

devCount	int[]	output：input array length = 1，output: data count

### 3.int initContextWithDevName(Object activity, String devName, Object hearBeatCallback, long[] contextHandle)

init lib with device name

activity	Object	input：Activity object to connect the device

devName	String	input：device name to connect, device mac address

hearBeatCallback	Object	input：triggered when receive heartbeat. callback type：com.extropies.common.CommonUtility.heartBeatCallback

contextHandle	long[]	output：array length = 1 when as input，devica hanld in array element when as output

### 4.int initContext(Object activity, String strFilter, int scanTimeout, Object enumCallback, int[] devCount, long[] contextHandle)

init lib

activity	Object	input：Activity object to connect the device

strFilter	String	input：string for BLE device enum, format device_name[####device_address], device_name could be part of full string, device_address is the mac address

scanTimeout	int	input：BLE enum timeout value，ms

enumCallback	Object	input：BLE enum call back，triggerd when found one device. callback type：com.extropies.common.CommonUtility.enumCallback

devNames	String[]	output：input data array length = PAEW_MAX_DEV_COUNT，output: device name array

contextHandle	long[]	output：array length = 1 when as input，devica hanld in array element when as output

### 5.int freeContext(long contextHandle)

contextHandle	long	input：device handle

### 6.int freeContextAndShutDown(long contextHandle)

power off and release lib res

contextHandle	long	input：device handle

### 7.int getDevInfo(long contextHandle, int devIndex, int devInfoType, PAEW_DevInfo[] devInfo)

get device info

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

devInfoType	int	input：设备信息类型，有效值为PAEW_DEV_INFOTYPE_XXX或几个PAEW_DEV_INFOTYPE_XXX的和
devInfo	PAEW_DevInfo[]	output：input为一个长度为1的数组，output的数组元素即为获取到的设备类型


### 9.int getLibraryVersion(byte[] pbVersion, int[] pnVersionLen)

获取库的版本号

pbVersion	byte[]	output：input为一个长度为4的数组，output的数组元素即为获取到的库的版本号

pnVersionLen	int[]	output：input为一个长度为1的数组，output的数组元素即为获取到的库的版本号的长度

### 10.int clearScreen(long contextHandle, int devIndex)

刷新屏幕

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

### 11.int getFPList(long contextHandle, int devIndex, FingerPrintID[] fpList, int[] fpListCount)

获取指纹列表

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

FingerPrintID	FingerPrintID[]	output：input为一个长度为3的数组，output的数组元素即为获取到的指纹ID列表

fpListCount	int[]	output：input为一个长度为1的数组，output的数组元素即为获取到的指纹的个数

### 12.int enrollFP(long contextHandle, int devIndex, Object enrollCallback)

录入指纹，新录入的指纹会占用第一个空闲位置。若需要获取本次录入存入的位置，可在录入前后分别调用一次getFPList，最后进行对比即可

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

enrollCallback	Object	input：指纹录入的回调接口，每获取到一个新的指纹状态，即调用一次此接口。接口类型为：com.extropies.bluetoothlib.BlueToothUtility.fpStateCallback

### 13.int verifyFP(long contextHandle, int devIndex, Object verifyCallback, FingerPrintID[] fpList, int[] fpListCount)
验证指纹

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-

verifyCallback	Object	input：指纹验证的回调接口，每获取到一个新的指纹状态，即调用一次此接口。接口类型为：com.extropies.bluetoothlib.BlueToothUtility.fpStateCallback

FingerPrintID	FingerPrintID[]	output：input为一个长度为3的数组，output的数组元素即为通过验证的指纹ID列表

fpListCount	int[]	output：input为一个长度为1的数组，output的数组元素即为通过验证的指纹的个数

### 14.int getFPState(long contextHandle, int devIndex)

获取指纹状态

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

### 15.int abortFP(long contextHandle, int devIndex)

终端当前指纹操作（指纹录入或指纹验证）

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

### 16.int deleteFP(long contextHandle, int devIndex, FingerPrintID[] pFPList)

删除指纹

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

FingerPrintID	FingerPrintID[]	input：需要删除的指纹列表


### 17.int calibrateFP(long contextHandle, int devIndex)

校正指纹传感器

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

### 18.int initPIN(long contextHandle, int devIndex, String strPIN)

初始化PIN码

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

strPIN	String	input：初始化的PIN码

### 19.int verifyPIN(long contextHandle, int devIndex, String strPIN)

验证PIN码

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

strPIN	String	input：需要验证的PIN码

### 20.int changePIN(long contextHandle, int devIndex, String strOldPIN, String strNewPIN)
修改PIN码

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

strOldPIN	String	input：旧PIN码

strNewPIN	String	input：修改的新PIN码

### 21.int formatDevice(long contextHandle, int devIndex)

格式化设备，清除设置的PIN码、录入的指纹、以及生成的种子

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

### 22.int generateSeed(long contextHandle, int devIndex, int seedLen, byte nN, byte T)

生成种子（用于WOOKONG_SOLO）

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

seedLen	int	input：生成助记词的熵的长度，取值为[16, 32]之内的4的倍数

nN	int	input：用于企业版，表示N

nT	int	input：用于企业版，表示T

### 23.int generateSeed_GetMnes(long contextHandle, int devIndex, int seedLen, String[] strMneWord, int[] checkIndex, int[] checkIndexCount)

生成并返回助记词组，以及需要考试的助记词索引

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

seedLen	int	input：生成助记词的熵的长度，取值为[16, 32]之内的4的倍数

strMneWord	String[]	output：input为一个长度为1的数组，output的数组元素即为生成的助记词组

checkIndex	int[]	output：input为一个长度为PAEW_MNE_INDEX_MAX_COUNT的数组，output的数组元素即为助记词考试的助记词索引

checkIndexCount	int[]	output：input为一个长度为1的数组，output的数组元素即为助记词考试的助记词索引个数

### 24.int generateSeed_CheckMnes(long contextHandle, int devIndex, String strMneWord)

将考试的助记词传入设备

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

strMneWord	String	input：用户考试input的助记词拼成的字符串，彼此用一个空格分割

### 25.int importMne(long contextHandle, int devIndex, String strMneWord)

导入助记词

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

strMneWord	String	input：需要导入的助记词，彼此由一个空格分割

### 26.int deriveTradeAddress(long contextHandle, int devIndex, byte nCoinType, int[] derivePath)

衍生币种地址

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

nCoinType	byte	input：衍生的币种类型

derivePath	int[]	input：衍生的路径

### 27.int getTradeAddress(long contextHandle, int devIndex, byte nCoinType, String[] strAddress)

获取衍生出的币种地址

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

nCoinType	byte	input：需要获取的币种类型

strAddress	String[]	output：input为一个长度为1的数组，output的数组元素即为获取到的币种地址

### 28.int ETHSign(long contextHandle, int devIndex, Object signCallback, byte[] transaction, byte[] signature, int[] sigLen)

ETH签名函数

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

signCallback	Object	input：蓝牙签名时的回调接口，用来给底层提供签名验证的类型（指纹、PIN码等），以及获取底层的签名状态等。回调接口的类型为：com.extropies.common.CommonUtility.signCallback

transaction	byte[]	input：待签名的ETH交易

signature	byte[]	output：input为一个长度为PAEW_ETH_SIG_MAX_LEN的数组，output的数组元素即为设备返回的签名

sigLen	int[]	output：input为一个长度为1的数组，output的数组元素即为返回的签名长度

### 29.int EOSSign(long contextHandle, int devIndex, Object signCallback, byte[] transaction, byte[] signature, int[] sigLen)

ETH签名函数

contextHandle	long	input：device handle

devIndex	int	input：设备索引号，有效值为0至devCount-1

signCallback	Object	input：蓝牙签名时的回调接口，用来给底层提供签名验证的类型（指纹、PIN码等），以及获取底层的签名状态等。回调接口的类型为：com.extropies.common.CommonUtility.signCallback

transaction	byte[]	input：待签名的EOS交易

signature	byte[]	output：input为一个长度为PAEW_EOS_SIG_MAX_LEN的数组，output的数组元素即为设备返回的签名

sigLen	int[]	output：input为一个长度为1的数组，output的数组元素即为返回的签名长度

## com.extropies.common.CommonUtility

### 1.enumCallback
**public interface enumCallback {**
    **void discoverDevice(String[] strDeviceNames);**
**}**

discoverDevice	每发现一个新设备，底层回调一次此接口。此接口的执行不可占用过长的时间

### 2.fpStateCallback
**public interface fpStateCallback {**
    **void pushFingerPrintState(int nFPState);**
**}**

pushFingerPrintState	在录入或验证指纹过程中，每获取一次指纹状态，回调一次此接口。此接口的执行不可占用过长的时间，最好仅用于更新界面。nFPState取值于PAEW_RET_XXXX

### 3.signCallback
**public interface signCallback {**
**int getAuthResult();**
**byte getAuthType();**
**int getPINResult();**
**String getPIN();**
**void putSignState(int nSignState);**
**}**
签名函数调用回调接口的流程如下：

1）	调用getAuthResult，用户选择签名认证类型的操作结果是确认或是取消。此接口应返回PAEW_RET_SUCCESS或PAEW_RET_DEV_OP_CANCEL。此接口若返回PAEW_RET_SUCCESS，签名函数继续执行。

2）	调用getAuthType，获取签名认证类型。

3）	若签名认证类型为PIN认证，则调用getPINResult，用户inputPIN的操作结果是确认或取消。此接口应返回PAEW_RET_SUCCESS或PAEW_RET_DEV_OP_CANCEL。此接口若返回PAEW_RET_SUCCESS，签名函数继续执行。

4）	若签名认证类型为PIN认证，且用户inputPIN的结果是确认，则调用getPIN，获取用户input的PIN码。获取到PIN码后，进行验证PIN码操作。若PIN码验证失败，且PIN码未锁死且PIN码剩余验证次数不是0，则返回步骤1）。

5）	若之前的步骤存在错误，签名终止。

6）	使用用户选择的签名认证类型，执行签名操作。

7）	若签名操作返回错误，且之前选择的不是PIN认证，则调用getPINResult，用户inputPIN的操作结果是确认或取消。此接口应返回PAEW_RET_SUCCESS或PAEW_RET_DEV_OP_CANCEL。此接口若返回PAEW_RET_SUCCESS，签名函数继续执行。

8）	若签名操作返回错误，且之前选择的不是PIN认证，且用户inputPIN的结果是确认，则调用getPIN，获取用户input的PIN码。获取到PIN码后，进行验证PIN码操作。若PIN码验证失败，且PIN码未锁死且PIN码剩余验证次数不是0，则重复步骤8）。

9）	若之前的步骤存在错误，则签名终止。

10）	执行签名操作。


### 4.heartBeatCallback
**public interface heartBeatCallback {**
    **void pushHeartBeatData(byte[] heartBeatData);**
    **void pushConnectState(boolean connected);**
**}**

pushHeartBeatData	每收到一个心跳包，底层回调一次此接口。目前推送的数据格式为：0x91 || PowerSource || PowerLevel。其中，

PowerSource为单字节数据，为0x00时，表示USB充电；为0x01时，表示电池供电。PowerLevel为一个单字节数据。此接口的执行不可占用过长的时间

pushConnectState	当设备连接、断开、或者收到心跳包时，此接口被底层回调一次

