sample中的BleMgr需要拷贝至你自己的project中,然后根据实际项目的协议格式修改
sample中,Activity中的AboutControl封装了设备控制和用户交互的代码,如果符合项目要求,也可以直接拷贝修改使用

# 初始化
```
MyBleCallback mBleCallback = new MyBleCallback();
BleSocket mBleSocket = new BleSocket(mActivity, mBleCallback);
BleMgr mBleMgr = new BleMgr(mBleSocket);
```
# 设置或更换控制的蓝牙设备
```
if (!mBleSocket.isClosed()) {
    mBleSocket.close();
    mBleSocket.reset();
}
mBleSocket.setBleFilterCondition("AABBCCDDEEFF", 0);
```
不要重新创建BleSocket对象,因为其内部会创建一个BleHelper,如果创建多个BleHelper,会生成多个BluetoothAdapter.LeScanCallback
android api在stopScan的时候不会把已设置的LeScanCallback给移除,所以会导致多次回调

# 控制蓝牙设备
```
mBleMgr.open();
```







