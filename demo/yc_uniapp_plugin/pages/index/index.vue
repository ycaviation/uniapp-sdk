<template>
	<view class="page">
		<view class="row">
			<!-- 		<text>扫描状态：</text>
			<text>{{msg}}</text> -->
		</view>
		<view class="row" v-show="showListView">
			<button class="button" size="mini" @click="startScan()">开始扫描</button>
			<!-- 			<button class="button" @click="stopScan()" size="mini">停止扫描</button>
			<button class="button" size="mini" @click="getAllScan()">获取所有</button>
			<button class="button" size="mini" @click="getConnected()">获取已连</button>
			<button class="button" size="mini" @click="getStatus()">获取状态</button> -->
		</view>

		<view class="row">
			<text>日志</text>
		</view>

		<view class="row" v-show="showListView">
			<text>设备列表</text>
			<text>({{deviceList.length}})</text>
		</view>
		<scroll-view class="border list" scroll-y="true" :style="{width:'93vw',height:'50vh'}" v-show="showListView">
			<view v-for="(item,index) in deviceList" :key="index" class="list-item" @click="toConnect(item.macAddress)">
				<view class="row" js>
					<view class="column">
						<text class="text">{{item.name}}</text>
						<text class="text">{{item.macAddress}}</text>
						<!-- 		<view class="row">
									<button size="mini" class="button" @click="toConnect(item.macAddress)">连接</button>
								<button v-if="item.connected" size="mini" @click="disConnect(item.deviceId)">断开连接</button>
						</view> -->
					</view>
					<text class="text">{{item.rssiValue}}</text>
				</view>
			</view>
		</scroll-view>
		<scroll-view class="border list" scroll-y="true" :style="{width:'93vw',height:'50vh'}" v-show="!showListView">
			<view v-for="(item,index) in deviceInfoList" :key="index" class="list-item"
				@click="deviceInfoItemClick(index)">
				<text class="text">{{item.text}}</text>
			</view>
		</scroll-view>
	</view>
</template>

<script>
	const ble = uni.requireNativePlugin('bluetooth-ycSdkPlugin');
	var _this;
	export default {
		data() {
			return {
				title: 'Plugin example app',
				deviceList: [],
				deviceInfoList: [{
						text: "1.DisConnect Device"
					},
					{
						text: "2.Health data"
					},
					{
						text: "3.Query"
					},
					{
						text: "4.Setting"
					},
					{
						text: "5.App Controller"
					},
					{
						text: "6.Device Controller"
					},
					{
						text: "7.ECG"
					},
					{
						text: "8.OtaDeviceWidget"
					},
					{
						text: "9.Collection data"
					},
					{
						text: "10.Watch face"
					},
					{
						text: "11.Log"
					}
				],
				showListView: true
			};
		},
		onLoad() {
			_this = this;
			// this.initListener();
			_this.showListView = true;
			_this.initMethods()
		},

		methods: {
			initMethods() {
				ble.initPlugin((res) => {
					console.log(res.message);
					// ble.getBluetoothState({}, (res) => {
					// 	console.log("蓝牙状态" + res.data);
					// 	if (res.data == 0) {
					// 		//已连接
					// 		_this.showListView = false;
					// 	} else {
					// 		_this.showListView = true;
					// 	}
					// });
					// 	uni.onBluetoothAdapterStateChange(res=>{
					// 		console.log('蓝牙状态变化', res);res.connectDevice
					// 	});
					// });
				});
			},
			//启动扫描
			startScan() {
				console.log('startScan');
				// uni.getSetting({
				// 	success(res) {
				// 		console.log('uniapp权限');	
				// 	}
				// })
				// plus.android.hasPermission(["android.permission.BLUETOOTH", "android.permission.BLUETOOTH_SCAN",
				// 	"android.permission.BLUETOOTH_CONNECT"
				// ],function(e){

				// });
				plus.android.requestPermissions(["android.permission.BLUETOOTH", "android.permission.BLUETOOTH_SCAN",
					"android.permission.BLUETOOTH_CONNECT"
				], function(e) {
					console.log('uniapp有权限' + e);
					uni.showLoading({
						title: '加载中'
					});
					ble.scanDevice(2, (res) => {
						uni.hideLoading();
						console.log(res.data);
						let list = Array.from(res.data);
						// this.deviceList = list;
						// console.log("deviceList长度" + this.deviceList.length);
						// this.deviceList.forEach(item => {
						// 	console.log("设备信息name:" + item.name + "--macAddress:" + item
						// 		.macAddress);

						// });
						//addItem(list)0
						_this.deviceList = [];
						list.forEach(item => {
							console.log("设备信息name:" + item.name + "--macAddress:" + item
								.macAddress);
							_this.deviceList.push(item);
							//  this.deviceList = [...this.deviceList, item];
						});
					});
				});
			},
			//连接设备
			toConnect(address) {
				uni.showLoading({
					title: '加载中'
				});
				ble.connectDevice(address, (res) => {
					uni.hideLoading();
					console.log("连接设备" +
						res.data);
					if (res.data == true) {
						uni.showToast({
							title: '连接成功',
							duration: 2000
						});
						//	uni.navigateBack();
						this.showListView = false;
					} else {
						uni.showToast({
							title: '连接失败',
							duration: 2000
						});
					}
				});
			},

			deviceInfoItemClick(index) {
				console.log('deviceInfoItemClick.index:' + index);
				switch (index) {
					case 0:
						uni.showLoading({
							title: '加载中'
						});
						ble.disconnectDevice((res) => {
							uni.hideLoading();
							uni.showToast({
								title: '断连成功',
								duration: 2000
							});
									this.showListView = true;
						});
						break;
					case 1:
						uni.navigateTo({
							url: "health_data/health_data"
						});
						break;
					case 2:
						uni.navigateTo({
							url: "query/query"
						});
						break;
					case 3:
						uni.navigateTo({
							url: "setting/setting"
						});
						break;
					case 4:
						uni.navigateTo({
							url: "appController/appController"
						});
						break;
					case 5:
						uni.navigateTo({
							url: "deviceController/deviceController"
						});
						break;
					case 6:
						uni.navigateTo({
							url: "ecg/ecg"
						});
						break;
					case 7:
						uni.navigateTo({
							url: "ota/ota"
						});
						break;
					case 8:
						uni.navigateTo({
							url: "collection_data/collection_data"
						});
						break;
					case 9:
						uni.navigateTo({
							url: "watch_face/watch_face"
						});
						break;
					case 10:
						uni.navigateTo({
							url: "log/log"
						});
						break;
				}
			}
		}
	}
</script>

<style lang="scss">
	.page {
		width: 100vw;
	}

	.row {
		display: flex;
		flex-direction: row;
		align-content: flex-start;
		align-items: flex-start;
		margin: 15px 10px;
		padding: 5px;

		.button {
			width: 100px;
			font-size: 11px;
			background-color: #003366;
			color: white;
		}
	}

	.border {
		border: solid 1px gray;
	}

	.list {
		padding-left: 3vw;
		padding-right: 3vw;
		padding-top: 3vw;

		.list-item {
			background-color: #f8f8f8;
			border: solid 1px darkgray;
			box-shadow: 1px 1px 3px;
			margin-bottom: 3vw;

			.text {
				height: 30px;
				line-height: 30px;
				margin-left: 5px;
				color: #003366;
			}

			.row {
				margin: 3px 10px !important;
				padding: 0 !important;
			}
		}
	}

	.log {
		width: 87vw;
		font-size: 13px;
		color: #003366;

		.log-bottom {
			height: 10vw;
		}
	}

	// .loading {
	// 	/* 样式按需自定义 */
	// 	position: fixed;
	// 	top: 50%;
	// 	left: 50%;
	// 	transform: translate(-50%, -50%);
	// }
</style>