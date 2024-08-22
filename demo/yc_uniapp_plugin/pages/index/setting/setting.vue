<template>
	<view class="page">


		<view style="margin-left: 20px;margin-right: 20px;">
			<text style="word-break: break-all;">{{ message }}</text>
		</view>
		<scroll-view class="list" scroll-y="true">
			<view v-for="(item,index) in settingList" :key="index" class="list-item" @click="settingItemClick(index)">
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
				title: 'Setting',
				message: "",
				settingList: [{
						text: "1.Sync phone time"
					},
					{
						text: "2.Step goal"
					},
					{
						text: "3.Sleep goal"
					},
					{
						text: "4.User info"
					},
					{
						text: "5.Skin color"
					},
					{
						text: "6.Unit"
					},
					{
						text: "7.NoDisturb"
					},
					{
						text: "8.Language"
					},
					{
						text: "9.Sedentary"
					},
					{
						text: "10.Wearing position"
					},
					{
						text: "11.Phone sysyem info"
					},
					{
						text: "12.AntiLost"
					},
					{
						text: "13.Info push(ANCS)"
					},
					{
						text: "14.Health monitoring(HR)"
					},
					{
						text: "15.Temperature monitoring(Deprecated)"
					},
					{
						text: "16.Heart rate alarm"
					},
					{
						text: "17.Blood pressure alarm"
					},
					{
						text: "18.Sp02 alarm"
					},
					{
						text: "19.Respiration rate alarm"
					},
					{
						text: "20.Temperature alarm"
					},
					{
						text: "21.Theme"
					},
					{
						text: "22.Wrist bright screen"
					},
					{
						text: "23.Sleep reminder"
					},
					{
						text: "24.Drink water reminder"
					}
				]
			};
		},

		methods: {
			onLoad() {
				_this = this;
			},
			settingItemClick(index) {
				// console.log("点击index:" + index + ",text:" + _this.settingList[index].text);
				uni.showLoading({
					title: '加载中'
				});

				switch (index) {
					case 0:
						ble.setDeviceSyncPhoneTime((res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = res.data;
						});
						break;
					case 1:
						ble.setDeviceStepGoal(10000, (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 2:
						ble.setDeviceSleepGoal([8, 30], (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 3:
						ble.setDeviceUserInfo([170, 65, 18, 0], (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 4:
						ble.setDeviceSkinColor(0, (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 5:
						ble.setDeviceUnit((res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 6:
						ble.setDeviceNotDisturb([true, 9, 30, 12, 0], (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 7:
						ble.setDeviceLanguage(0, (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 8:
						ble.setDeviceSedentary([9, 30, 12, 0, 14, 0, 18, 30, 30], (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 9:
						ble.setDeviceWearingPosition(0, (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 10:
						ble.setPhoneSystemInfo((res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 11:
						ble.setDeviceAntiLost(true, (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 12:
						ble.setDeviceInfoPush([0, 1], (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 13:
						ble.setDeviceHealthMonitoringMode((res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 14:
						ble.setDeviceTemperatureMonitoringMode((res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 15:
						ble.setDeviceHeartRateAlarm((res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 16:
						ble.setDeviceBloodPressureAlarm([160, 120, 80, 60], (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 17:
						ble.setDeviceBloodOxygenAlarm((res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 18:
						ble.setDeviceRespirationRateAlarm([30, 6], (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 19:
						ble.setDeviceTemperatureAlarm(["37.3", "33"], (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 20:
						ble.queryDeviceTheme((res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 21:
						ble.setDeviceWristBrightScreen(true, (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 22:
						ble.setDeviceSleepReminder([22, 30], (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					case 23:
						ble.setDevicePeriodicReminderTask([9, 30, 18, 0, 0], (res) => {
							uni.hideLoading();
							console.log(res.data);
							_this.message = "操作成功";
						});
						break;
					default:
						break;
				}
			}
		}
	}
</script>

<style lang="scss">
	.page {
		padding-top: 20px;
		padding-bottom: 20px;
	}

	.row {
		display: flex;
		flex-direction: row;
		align-content: flex-start;
		align-items: flex-start;

	}

	.list {
		margin-top: 100px;
		margin-bottom: 100px;

		.list-item {
			background-color: #f8f8f8;

			.text {
				height: 50px;
				line-height: 50px;
				margin-left: 20px;
				color: #003366;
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
</style>