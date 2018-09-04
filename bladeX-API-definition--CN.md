# bladeX API

## 一、	常量定义
### 1.	预定义常量

**INVALID_DEV_INDEX**	
-1	
设备索引值，无效值，用于初始化

**PAEW_COIN_TYPE_INVALID**	
0xFF	
币种类型：无效值，用于初始化

**PAEW_COIN_TYPE_BTC**	
0x00	
币种类型：比特币

**PAEW_COIN_TYPE_ETH**
0x01	
币种类型：以太坊

**PAEW_COIN_TYPE_CYB**
0x02	
币种类型：CYB

**PAEW_COIN_TYPE_EOS**	
0x03	
币种类型：EOS

**PAEW_COIN_TYPE_LTC**	
0x04	
币种类型：LTC

**PAEW_COIN_TYPE_NEO**	
0x05	
币种类型：NEO

**PAEW_COIN_TYPE_ETC**	
0x06	
币种类型：ETC

**PAEW_COIN_TYPE_BTC_NEST	**
0x07	
币种类型：BTC_NEST，P2WPKH nested in BIP16 P2SH

**PAEW_COIN_TYPE_BTC_WIT	**
0x08	
币种类型：BIT_WIT，P2WPKH

**PAEW_BTC_SIG_MAX_LEN**	
0x70	
比特币签名值长度

**PAEW_ETH_SIG_MAX_LEN	**
0x45	
以太坊签名值长度

**PAEW_CYB_SIG_MAX_LEN**	
0x41	
CYB签名值长度

**PAEW_EOS_SIG_MAX_LEN**	
0x80	
EOS签名值长度

**PAEW_LTC_SIG_MAX_LEN**	
0x70	
LTC签名值长度

**PAEW_NEO_SIG_MAX_LEN**	
0x70	
NEO签名值长度

**PAEW_COIN_ADDRESS_MAX_LEN**	
0x80	
地址最大长度

**PAEW_DEV_TYPE_HID**	
0x00	
设备类型：HID设备

**PAEW_DEV_TYPE_BT**	
0x01	
设备类型：蓝牙设备

**PAEW_MNE_MAX_LEN**	
512	
助记词组的最大长度

**PAEW_MNE_INDEX_MAX_COUNT**	
32	
助记词组中助记词的最大个数

**PAEW_SIGN_AUTH_TYPE_PIN**	
0x00	
签名使用PIN验证

**PAEW_SIGN_AUTH_TYPE_FP	**
0x01	
签名使用指纹验证

**PAEW_PIN_MAX_LEN**	
0x20	
PIN码的最大长度

**PAEW_MAX_DEV_COUNT**	
16	
中间件支持的最大设备数量

### 2.	函数返回值
PAEW_RET_SUCCESS	0x00000000	执行成功

PAEW_RET_UNKOWN_FAIL	0x80000001	未知错误

PAEW_RET_ARGUMENTBAD	0x80000002	参数错误

PAEW_RET_HOST_MEMORY	0x80000003	主机内存不足

PAEW_RET_DEV_ENUM_FAIL	0x80000004	设备枚举失败

PAEW_RET_DEV_OPEN_FAIL	0x80000005	设备连接失败

PAEW_RET_DEV_COMMUNICATE_FAIL	0x80000006	设备通信失败，一般由设备断开导致

PAEW_RET_DEV_NEED_PIN	0x80000007	设备未登录，需要输入PIN码

PAEW_RET_DEV_OP_CANCEL	0x80000008	操作取消

PAEW_RET_DEV_KEY_NOT_RESTORED	0x80000009	当前操作需要从多个设备中恢复交易公私钥，但当前状态不满足

PAEW_RET_DEV_KEY_ALREADY_RESTORED	0x8000000A	当前操作不需要从多个设备中恢复交易公私钥，但当前状态不满足

PAEW_RET_DEV_COUNT_BAD	0x8000000B	设备数量错误，例如七龙珠初始化时的设备数量不等于N，或者七龙珠恢复公私钥时数量小于T或大于N

PAEW_RET_DEV_RETDATA_INVALID	0x8000000C	设备返回的数据的结构错误

PAEW_RET_DEV_AUTH_FAIL	0x8000000D	当前操作由于设备权限问题而失败

PAEW_RET_DEV_STATE_INVALID	0x8000000E	设备状态错误，例如设备的生命周期错误

PAEW_RET_DEV_WAITING	0x8000000F	设备当前正在等待用户操作

PAEW_RET_DEV_COMMAND_INVALID	0x80000010	设备的返回数据无效

PAEW_RET_DEV_RUN_COMMAND_FAIL	0x80000011	设备的返回数据表示设备指令执行失败

PAEW_RET_DEV_HANDLE_INVALID	0x80000012	设备的句柄无效

PAEW_RET_COS_TYPE_INVALID	0x80000013	设备类型的取值必须为PAEW_DEV_INFO_COS_TYPE_XXX

PAEW_RET_COS_TYPE_NOT_MATCH	0x80000014	当前设备的类型与当前操作不符，例如在七龙珠设备上调用了用于个人版设备的函数，或者
当前的参数暗指操作个人版设备，但当前设备类型是七龙珠设备
PAEW_RET_DEV_BAD_SHAMIR_SPLIT	0x80000015	七龙珠设备在处理密钥分量时出错

PAEW_RET_DEV_NOT_ONE_GROUP	0x80000016	七龙珠设备不是同一组设备

PAEW_RET_BUFFER_TOO_SAMLL	0x80000017	传入的接收缓冲区空间不足

PAEW_RET_TX_PARSE_FAIL	0x80000018	交易解析失败

PAEW_RET_TX_UTXO_NEQ	0x80000019	UTXO的数量与交易的INPUT数量不相等

PAEW_RET_TX_INPUT_TOO_MANY	0x8000001A	交易的INPUT数量大于100

PAEW_RET_MUTEX_ERROR	0x8000001B	系统互斥量错误

PAEW_RET_COIN_TYPE_INVALID	0x8000001C	币种类型必须是PAEW_COIN_TYPE_XXX

PAEW_RET_COIN_TYPE_NOT_MATCH	0x8000001D	币种类型必须与传入PAEW_DeriveTradeAddress的币种相同

PAEW_RET_DERIVE_PATH_INVALID	0x8000001E	衍生路径必须以0x00000000开始，表示m

PAEW_RET_NOT_SUPPORTED	0x8000001F	不支持的操作

PAEW_RET_INTERNAL_ERROR	0x80000020	库内部错误

PAEW_RET_BAD_N_T	0x80000021	N或T错误

PAEW_RET_TARGET_DEV_INVALID	0x80000022	七龙珠设备在读取公钥或签名前，没有预先调用PAEW_DeriveTradeAddress

PAEW_RET_CRYPTO_ERROR	0x80000023	密码运算错误

PAEW_RET_DEV_TIMEOUT	0x80000024	操作超时

PAEW_RET_DEV_PIN_LOCKED	0x80000025	PIN码由于试错过多被锁定

PAEW_RET_DEV_PIN_CONFIRM_FAIL	0x80000026	要求输入两次相同的PIN码时出错

PAEW_RET_DEV_PIN_VERIFY_FAIL	0x80000027	验证PIN码失败

PAEW_RET_DEV_CHECKDATA_FAIL	0x80000028	设备收到的数据校验失败，一般由于CRC无效导致

PAEW_RET_DEV_DEV_OPERATING	0x80000029	用户正在设备上操作，需要软件等待

PAEW_RET_DEV_PIN_UNINIT	0x8000002A	设备PIN未初始化

PAEW_RET_DEV_BUSY	0x8000002B	设备正忙
PAEW_RET_DEV_ALREADY_AVAILABLE	0x8000002C	设备已经可用，不需要再次abort

PAEW_RET_DEV_DATA_NOT_FOUND	0x8000002D	请求的数据在设备中未找到

PAEW_RET_DEV_SENSOR_ERROR	0x8000002E	设备传感器（指纹传感器）错误

PAEW_RET_DEV_STORAGE_ERROR	0x8000002F	设备存储错误

PAEW_RET_DEV_STORAGE_FULL	0x80000030	设备存储已满

PAEW_RET_DEV_FP_COMMON_ERROR	0x80000031	指纹错误（如指纹验证错误、指纹录入错误等）

PAEW_RET_DEV_FP_REDUNDANT	0x80000032	指纹录入重复

PAEW_RET_DEV_FP_GOOG_FINGER	0x80000033	指纹单步录入成功

PAEW_RET_DEV_FP_NO_FINGER	0x80000034	传感器未检测到指纹特征

PAEW_RET_DEV_FP_NOT_FULL_FINGER	0x80000035	传感器未检测到完整的指纹

PAEW_RET_DEV_FP_BAD_IMAGE	0x80000036	传感器检测到的指纹图像不可用

PAEW_RET_DEV_LOW_POWER	0x80000037	设备电量低

PAEW_RET_DEV_TYPE_INVALID	0x80000038	传入的设备类型无效

PAEW_RET_NO_VERIFY_COUNT	0x80000039	签名时，指纹验证次数耗尽

PAEW_RET_AUTH_CANCEL	0x8000003A	暂未使用

### 3.	设备信息相关常量

以下常量定义用于设备信息

PAEW_DEV_INFOTYPE_PIN_STATE	0x00000001	设备信息的类型：PIN状态，表示PIN是否登录，或者PIN未设置

PAEW_DEV_INFOTYPE_COS_TYPE	0x00000002	设备信息的类型：COS类型，例如七龙珠或个人版

PAEW_DEV_INFOTYPE_CHAIN_TYPE	0x00000004	设备信息的类型：链类型，例如正式链或测试链

PAEW_DEV_INFOTYPE_SN	0x00000008	设备信息的类型：设备序列号

PAEW_DEV_INFOTYPE_COS_VERSION	0x00000010	设备信息的类型：COS版本号

PAEW_DEV_INFOTYPE_LIFECYCLE	0x00000020	设备信息的类型：设备生命周期

PAEW_DEV_INFO_PIN_INVALID_STATE	0xFF	PIN状态：无效值，用于初始化

PAEW_DEV_INFO_PIN_LOGOUT	0x00	PIN状态：未登录

PAEW_DEV_INFO_PIN_LOGIN	0x01	PIN状态：已登录

PAEW_DEV_INFO_PIN_LOCKED	0x02	PIN状态：已锁死

PAEW_DEV_INFO_PIN_UNSET	0x03	PIN状态：未设置

PAEW_DEV_INFO_CHAIN_TYPE_FORMAL	0x01	链类型：正式链

PAEW_DEV_INFO_CHAIN_TYPE_TEST	0x02	链类型：测试链

PAEW_DEV_INFO_SN_LEN	0x20	设备序列号：最大长度

PAEW_DEV_INFO_COS_VERSION_LEN	0x04	COS版本号：长度

PAEW_DEV_INFO_COS_TYPE_INVALID	0xFF	COS类型：无效值，用于初始化

PAEW_DEV_INFO_COS_TYPE_DRAGONBALL	0x00	COS类型：七龙珠

PAEW_DEV_INFO_COS_TYPE_PERSONAL	0x01	COS类型：个人版

PAEW_DEV_INFO_COS_TYPE_BIO	0x02	COS类型：指纹版

PAEW_DEV_INFO_LIFECYCLE_INVALID	0xFF	设备生命周期：无效值，用于初始化

PAEW_DEV_INFO_LIFECYCLE_AGREE	0x01	设备生命周期：等待密钥协商或生成种子

PAEW_DEV_INFO_LIFECYCLE_USER	0x02	设备生命周期：已生成种子，可正常使用

PAEW_DEV_INFO_LIFECYCLE_PRODUCE	0x04	设备生命周期：生产状态，不可使用

PAEW_DEV_INFO_SESSKEY_HASH_LEN	0x04	七龙珠会话密钥HASH：长度

PAEW_DEV_INFO_N_T_INVALID	0x04	七龙珠N/T：无效值，用于初始化

PAEW_DEV_INFO_LCD_NULL	0x00000000	

PAEW_DEV_INFO_LCD_SHOWLOGO	0x00000001	

PAEW_DEV_INFO_LCD_WAITTING	0x00000002	

PAEW_DEV_INFO_LCD_SHOWOK	0x00000004	

PAEW_DEV_INFO_LCD_SHOWCANCEL	0x00000008	

PAEW_DEV_INFO_LCD_SHOWSKEYHASH	0x00000010	

PAEW_DEV_INFO_LCD_SHOWADDRESS	0x00000020	

PAEW_DEV_INFO_LCD_SHOWBTCSIGN	0x00000040	

PAEW_DEV_INFO_LCD_SHOWETHSIGN	0x00000080	

PAEW_DEV_INFO_LCD_SETNEWPIN	0x00000100	

PAEW_DEV_INFO_LCD_CHANGEPIN	0x00000200	

PAEW_DEV_INFO_LCD_VERIFYPIN	0x00000400	

PAEW_DEV_INFO_LCD_PINLOCKED	0x00000800	

PAEW_DEV_INFO_LCD_FORMAT	0x00001000	

PAEW_DEV_INFO_LCD_REBOOT	0x00002000	

PAEW_DEV_INFO_LCD_SHOWBIP39	0x00004000	

PAEW_DEV_INFO_LCD_CHECKBIP39	0x00008000	

PAEW_DEV_INFO_LCD_SHOWBTSSIGN	0x00010000	

PAEW_DEV_INFO_LCD_PINERROR 	0x00020000	

PAEW_DEV_INFO_LCD_SELECT_MNENUM	0x00040000	

PAEW_DEV_INFO_LCD_SHOWM	0x00080000	

PAEW_DEV_INFO_LCD_SHOWTIMEOUT	0x00100000	

PAEW_DEV_INFO_LCD_SHOWEOSSIGN	0x00200000	

PAEW_DEV_INFO_LCD_SHOWFAIL	0x00400000	

PAEW_DEV_INFO_LCD_SHOWNEOSIGN	0x00800000	

PAEW_DEV_INFO_LCD_WAITING_TIMEOUT	0x01000000	

PAEW_DEV_INFO_LCD_GET_MNENUM	0x02000000	

PAEW_DEV_INFO_LCD_GETMNE_BYDEV	0x04000000	

### 4.	PAEW_DevInfo
属性定义：

ucPINState	byte	PIN状态，有效值为PAEW_DEV_INFO_PIN_XX

ucCOSType	byte	COS类型，有效值为PAEW_DEV_INFO_COS_TYPE_XXX

ucChainType	byte	链类型，有效值为PAEW_DEV_INFO_CHAIN_TYPE_XXX

nLcdState	long	屏幕状态，有效值为PAEW_DEV_INFO_LCD_XXX

pbSerialNumber	byte[PAEW_DEV_INFO_SN_LEN]	设备序列号，当前内容为ASCII码序列

pbCOSVersion	byte[PAEW_DEV_INFO_COS_VERSION_LEN]	设备COS版本号

ucLifeCycle	byte	设备生命周期，有效值为PAEW_DEV_INFO_LIFECYCLE_XXX

pbSessKeyHash	byte[PAEW_DEV_INFO_SESSKEY_HASH_LEN]	七龙珠设备的会话密钥HASH值，相同HASH值的设备为同一组设备

nN	byte	七龙珠设备的N值

nT	byte	七龙珠设备的T值

方法定义：

String toString(int nSNLen)

retValue	final int	输入：需要转换的返回值，有效值为PAEW_RET_XXX

### 5.	指纹相关
常量定义：
PAEW_FP_ID_LEN	0x01	指纹ID的数据长度

FingerPrintID结构体定义：

data	byte[PAEW_FP_ID_LEN]	指纹ID的数据域

## 二、	com.extropies.common.MiddlewareInterface

**PAEW_DevInfo**

ucPINState	byte	PIN状态，有效值为PAEW_DEV_INFO_PIN_XX

ucCOSType	byte	COS类型，有效值为PAEW_DEV_INFO_COS_TYPE_XXX

ucChainType	byte	链类型，有效值为PAEW_DEV_INFO_CHAIN_TYPE_XXX

nLcdState	long	屏幕状态，有效值为PAEW_DEV_INFO_LCD_XXX

pbSerialNumber	byte[PAEW_DEV_INFO_SN_LEN]	设备序列号，当前内容为ASCII码序列

pbCOSVersion	byte[PAEW_DEV_INFO_COS_VERSION_LEN]	设备COS版本号

ucLifeCycle	byte	设备生命周期，有效值为PAEW_DEV_INFO_LIFECYCLE_XXX

pbSessKeyHash	byte[PAEW_DEV_INFO_SESSKEY_HASH_LEN]	七龙珠设备的会话密钥HASH值，相同HASH值的设备为同一组设备

nN	byte	七龙珠设备的N值

nT	byte	七龙珠设备的T值

**1.String toString(int nSNLen)**

将设备信息转换为字符串

nSNLen	int	输入：序列号的有效长度

PAEW_RET_SUCCESS	函数执行成功


**2.String getReturnString(final int retValue)**

将方法返回值转换为字符串	

输入：需要转换的返回值，有效值为PAEW_RET_XXX

**3.int getDeviceList(Object activity, String strFilter, int scanTimeout, Object enumCallback, String[] devNames, int[] devCount)**

获取设备列表

activity	Object	输入：连接设备需要的Activity对象

strFilter	String	输入：蓝牙枚举的过滤字符串，格式为device_name[####device_address]，其中device_name可以为目标设备名的一部分，device_address为目标设备地址

scanTimeout	int	输入：蓝牙枚举的超时时间，单位为ms

enumCallback	Object	输入：蓝牙枚举时的回调接口，每搜索到一个新的蓝牙设备，此回调接口被调用一次。回调接口的类型为：com.extropies.common.CommonUtility.enumCallback

devNames	String[]	输出：输入为一个长度为PAEW_MAX_DEV_COUNT的数组，输出为设备名称数组

devCount	int[]	输出：输入为一个长度为1的数组，输出的数组元素即为枚举到的设备数量

**4.int initContextWithDevName(Object activity, String devName, Object hearBeatCallback, long[] contextHandle)**

使用设备名称来初始化接口库

activity	Object	输入：连接设备需要的Activity对象

devName	String	输入：需要连接的设备名称。如果为蓝牙设备，则传入的为蓝牙设备的地址字符串

hearBeatCallback	Object	输入：蓝牙心跳时调用的回调接口，每收到一次心跳包，此回调接口被调用一次。回调接口的类型为：com.extropies.common.CommonUtility.heartBeatCallback

contextHandle	long[]	输出：输入为一个长度为1的数组，输出的数组元素即为初始化后的库的上下文句柄

**5.int initContext(Object activity, String strFilter, int scanTimeout, Object enumCallback, int[] devCount, long[] contextHandle)**

初始化接口库

参数名称	参数类型	参数说明
activity	Object	输入：连接设备需要的Activity对象
strFilter	String	输入：蓝牙枚举的过滤字符串，格式为device_name[####device_address]，其中device_name可以为目标设备名的一部分，device_address为目标设备地址
scanTimeout	int	输入：蓝牙枚举的超时时间，单位为ms
enumCallback	Object	输入：蓝牙枚举时的回调接口，每搜索到一个新的蓝牙设备，此回调接口被调用一次。回调接口的类型为：com.extropies.bluetoothlib.BlueToothUtility.enumCallback
devCount	int[]	输出：输入为一个长度为1的数组，输出的数组元素即为枚举到的设备数量
contextHandle	long[]	输出：输入为一个长度为1的数组，输出的数组元素即为初始化后的库的上下文句柄

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
6.	int freeContext(long contextHandle)
释放接口库资源

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
7.	int freeContextAndShutDown(long contextHandle)
关闭电源，并释放接口库资源

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
8.	int getDevInfo(long contextHandle, int devIndex, int devInfoType, PAEW_DevInfo[] devInfo)
获取设备信息

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
devInfoType	int	输入：设备信息类型，有效值为PAEW_DEV_INFOTYPE_XXX或几个PAEW_DEV_INFOTYPE_XXX的和
devInfo	PAEW_DevInfo[]	输出：输入为一个长度为1的数组，输出的数组元素即为获取到的设备类型

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
9.	int getLibraryVersion(byte[] pbVersion, int[] pnVersionLen)
获取库的版本号

参数名称	参数类型	参数说明
pbVersion	byte[]	输出：输入为一个长度为4的数组，输出的数组元素即为获取到的库的版本号
pnVersionLen	int[]	输出：输入为一个长度为1的数组，输出的数组元素即为获取到的库的版本号的长度

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
10.	int clearScreen(long contextHandle, int devIndex)
刷新屏幕

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
11.	int getFPList(long contextHandle, int devIndex, FingerPrintID[] fpList, int[] fpListCount)
获取指纹列表

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
FingerPrintID	FingerPrintID[]	输出：输入为一个长度为3的数组，输出的数组元素即为获取到的指纹ID列表
fpListCount	int[]	输出：输入为一个长度为1的数组，输出的数组元素即为获取到的指纹的个数

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
12.	int enrollFP(long contextHandle, int devIndex, Object enrollCallback)
录入指纹，新录入的指纹会占用第一个空闲位置。若需要获取本次录入存入的位置，可在录入前后分别调用一次getFPList，最后进行对比即可

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
enrollCallback	Object	输入：指纹录入的回调接口，每获取到一个新的指纹状态，即调用一次此接口。接口类型为：com.extropies.bluetoothlib.BlueToothUtility.fpStateCallback

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
13.	int verifyFP(long contextHandle, int devIndex, Object verifyCallback, FingerPrintID[] fpList, int[] fpListCount)
验证指纹

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
verifyCallback	Object	输入：指纹验证的回调接口，每获取到一个新的指纹状态，即调用一次此接口。接口类型为：com.extropies.bluetoothlib.BlueToothUtility.fpStateCallback
FingerPrintID	FingerPrintID[]	输出：输入为一个长度为3的数组，输出的数组元素即为通过验证的指纹ID列表
fpListCount	int[]	输出：输入为一个长度为1的数组，输出的数组元素即为通过验证的指纹的个数

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
14.	int getFPState(long contextHandle, int devIndex)
获取指纹状态

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
15.	int abortFP(long contextHandle, int devIndex)
终端当前指纹操作（指纹录入或指纹验证）

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
16.	int deleteFP(long contextHandle, int devIndex, FingerPrintID[] pFPList)
删除指纹

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
FingerPrintID	FingerPrintID[]	输入：需要删除的指纹列表

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
17.	int calibrateFP(long contextHandle, int devIndex)
校正指纹传感器

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
18.	int initPIN(long contextHandle, int devIndex, String strPIN)
初始化PIN码

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
strPIN	String	输入：初始化的PIN码

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
19.	int verifyPIN(long contextHandle, int devIndex, String strPIN)
验证PIN码

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
strPIN	String	输入：需要验证的PIN码

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
20.	int changePIN(long contextHandle, int devIndex, String strOldPIN, String strNewPIN)
修改PIN码

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
strOldPIN	String	输入：旧PIN码
strNewPIN	String	输入：修改的新PIN码

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
21.	int formatDevice(long contextHandle, int devIndex)
格式化设备，清除设置的PIN码、录入的指纹、以及生成的种子

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
22.	int generateSeed(long contextHandle, int devIndex, int seedLen, byte nN, byte T)
生成种子（用于WOOKONG_SOLO）

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
seedLen	int	输入：生成助记词的熵的长度，取值为[16, 32]之内的4的倍数
nN	int	输入：用于企业版，表示N
nT	int	输入：用于企业版，表示T

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
23.	int generateSeed_GetMnes(long contextHandle, int devIndex, int seedLen, String[] strMneWord, int[] checkIndex, int[] checkIndexCount)
生成并返回助记词组，以及需要考试的助记词索引

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
seedLen	int	输入：生成助记词的熵的长度，取值为[16, 32]之内的4的倍数
strMneWord	String[]	输出：输入为一个长度为1的数组，输出的数组元素即为生成的助记词组
checkIndex	int[]	输出：输入为一个长度为PAEW_MNE_INDEX_MAX_COUNT的数组，输出的数组元素即为助记词考试的助记词索引
checkIndexCount	int[]	输出：输入为一个长度为1的数组，输出的数组元素即为助记词考试的助记词索引个数

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
24.	int generateSeed_CheckMnes(long contextHandle, int devIndex, String strMneWord)
将考试的助记词传入设备

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
strMneWord	String	输入：用户考试输入的助记词拼成的字符串，彼此用一个空格分割

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
25.	int importMne(long contextHandle, int devIndex, String strMneWord)
导入助记词

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
strMneWord	String	输入：需要导入的助记词，彼此由一个空格分割

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
26.	int deriveTradeAddress(long contextHandle, int devIndex, byte nCoinType, int[] derivePath)
衍生币种地址

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
nCoinType	byte	输入：衍生的币种类型
derivePath	int[]	输入：衍生的路径

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
27.	int getTradeAddress(long contextHandle, int devIndex, byte nCoinType, String[] strAddress)
获取衍生出的币种地址

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
nCoinType	byte	输入：需要获取的币种类型
strAddress	String[]	输出：输入为一个长度为1的数组，输出的数组元素即为获取到的币种地址

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
28.	int ETHSign(long contextHandle, int devIndex, Object signCallback, byte[] transaction, byte[] signature, int[] sigLen)
ETH签名函数

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
signCallback	Object	输入：蓝牙签名时的回调接口，用来给底层提供签名验证的类型（指纹、PIN码等），以及获取底层的签名状态等。回调接口的类型为：com.extropies.common.CommonUtility.signCallback
transaction	byte[]	输入：待签名的ETH交易
signature	byte[]	输出：输入为一个长度为PAEW_ETH_SIG_MAX_LEN的数组，输出的数组元素即为设备返回的签名
sigLen	int[]	输出：输入为一个长度为1的数组，输出的数组元素即为返回的签名长度

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
29.	int EOSSign(long contextHandle, int devIndex, Object signCallback, byte[] transaction, byte[] signature, int[] sigLen)
ETH签名函数

参数名称	参数类型	参数说明
contextHandle	long	输入：初始化库时得到的上下文句柄
devIndex	int	输入：设备索引号，有效值为0至devCount-1
signCallback	Object	输入：蓝牙签名时的回调接口，用来给底层提供签名验证的类型（指纹、PIN码等），以及获取底层的签名状态等。回调接口的类型为：com.extropies.common.CommonUtility.signCallback
transaction	byte[]	输入：待签名的EOS交易
signature	byte[]	输出：输入为一个长度为PAEW_EOS_SIG_MAX_LEN的数组，输出的数组元素即为设备返回的签名
sigLen	int[]	输出：输入为一个长度为1的数组，输出的数组元素即为返回的签名长度

返回值	返回值说明
PAEW_RET_SUCCESS	函数执行成功
其它值	详见“函数返回值”
三、	com.extropies.common.CommonUtility
1.	enumCallback
public interface enumCallback {
    void discoverDevice(String[] strDeviceNames);
}

接口名称	接口说明
discoverDevice	每发现一个新设备，底层回调一次此接口。此接口的执行不可占用过长的时间
2.	fpStateCallback
public interface fpStateCallback {
    void pushFingerPrintState(int nFPState);
}

接口名称	接口说明
pushFingerPrintState	在录入或验证指纹过程中，每获取一次指纹状态，回调一次此接口。此接口的执行不可占用过长的时间，最好仅用于更新界面。nFPState取值于PAEW_RET_XXXX
3.	signCallback
public interface signCallback {
int getAuthResult();
byte getAuthType();
int getPINResult();
String getPIN();
void putSignState(int nSignState);
}
签名函数调用回调接口的流程如下：
1）	调用getAuthResult，用户选择签名认证类型的操作结果是确认或是取消。此接口应返回PAEW_RET_SUCCESS或PAEW_RET_DEV_OP_CANCEL。此接口若返回PAEW_RET_SUCCESS，签名函数继续执行。
2）	调用getAuthType，获取签名认证类型。
3）	若签名认证类型为PIN认证，则调用getPINResult，用户输入PIN的操作结果是确认或取消。此接口应返回PAEW_RET_SUCCESS或PAEW_RET_DEV_OP_CANCEL。此接口若返回PAEW_RET_SUCCESS，签名函数继续执行。
4）	若签名认证类型为PIN认证，且用户输入PIN的结果是确认，则调用getPIN，获取用户输入的PIN码。获取到PIN码后，进行验证PIN码操作。若PIN码验证失败，且PIN码未锁死且PIN码剩余验证次数不是0，则返回步骤1）。
5）	若之前的步骤存在错误，签名终止。
6）	使用用户选择的签名认证类型，执行签名操作。
7）	若签名操作返回错误，且之前选择的不是PIN认证，则调用getPINResult，用户输入PIN的操作结果是确认或取消。此接口应返回PAEW_RET_SUCCESS或PAEW_RET_DEV_OP_CANCEL。此接口若返回PAEW_RET_SUCCESS，签名函数继续执行。
8）	若签名操作返回错误，且之前选择的不是PIN认证，且用户输入PIN的结果是确认，则调用getPIN，获取用户输入的PIN码。获取到PIN码后，进行验证PIN码操作。若PIN码验证失败，且PIN码未锁死且PIN码剩余验证次数不是0，则重复步骤8）。
9）	若之前的步骤存在错误，则签名终止。
10）	执行签名操作。

签名函数的伪代码如下：
do {
    if (MiddlewareInterface.PAEW_RET_SUCCESS != getAuthResult()) {
        return;
    }
    nAuthType = getAuthType();
    if (Middleware.PAEW_SIGN_AUTH_TYPE_PIN == nAuthType) {
        if (MiddlewareInterface.PAEW_RET_SUCCESS != getPINResult()) {
            return;
        }
        strPIN = getPIN();
        verify PIN
    }
} while((nAuthType != Middleware.PAEW_SIGN_AUTH_TYPE_FP) && ((verifyPIN failed) && (PIN is not locked) && (PIN verify count is greater than 0)));
if (error) return;

nResult = (do signature with user selected authenticate type (finger print or PIN))
if ((MiddlewareInterface.PAEW_RET_SUCCESS != nResult) && (Middleware.PAEW_SIGN_AUTH_TYPE_PIN != nAuthType)) {
    if (MiddlewareInterface.PAEW_RET_SUCCESS != getPINResult()) {
        return;
    }
    do {
        strPIN = getPIN();
        verify PIN
    }while((verifyPIN failed) && (PIN is not locked) && (PIN verify count is greater than 0));
	if (error) return;
    (do signature with PIN authority)
}
4.	heartBeatCallback
public interface heartBeatCallback {
    void pushHeartBeatData(byte[] heartBeatData);
    void pushConnectState(boolean connected);
}

接口名称	接口说明
pushHeartBeatData	每收到一个心跳包，底层回调一次此接口。目前推送的数据格式为：0x91 || PowerSource || PowerLevel。其中，PowerSource为单字节数据，为0x00时，表示USB充电；为0x01时，表示电池供电。PowerLevel为一个单字节数据。此接口的执行不可占用过长的时间
pushConnectState	当设备连接、断开、或者收到心跳包时，此接口被底层回调一次

