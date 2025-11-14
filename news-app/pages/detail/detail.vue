<template>
	<view>		
		<view class="detail">
			<view class="title">{{detailObj.title}}</view>
			<view class="info">
				<view class="author">编辑：{{detailObj.author}}</view>
				<view class="time">发布时间：{{detailObj.posttime}}</view>
			</view>
			<view class="content">
				<rich-text :nodes="detailObj.content"></rich-text>
			</view>
		</view>
	</view>
</template>

<script>
	import {parseTime} from '@/utils/tool.js'
	
	let options;
	export default {
		data() {
			return {
				detailObj:{}
			};
		},
		onLoad(event){
			options=event;
			this.getDetail(options)
		},
		methods:{
			//获取详情
			getDetail(){
				uni.request({
					url:"https://ku.qingnian8.com/dataApi/news/detail.php",
					data:options,
					success:res=>{						
						res.data.posttime=parseTime(res.data.posttime)
						res.data.content = res.data.content.replace(/<img/gi,'<img style="max-width:100%;"');
						this.detailObj=res.data
						let historyArr=uni.getStorageSync("historyArr") || [];		
						
						let oneData={
							id:this.detailObj.id,
							classid:this.detailObj.classid,
							picurl:this.detailObj.picurl,
							title:this.detailObj.title,
							looktime:parseTime(Date.now())
						}
						
						let index= historyArr.findIndex(item=>{
							return item.id==oneData.id
						})
						if(index>=0){
							historyArr.splice(index,1)							
						}
						
						historyArr.unshift(oneData);
						historyArr=historyArr.slice(0,10);
						
						uni.setStorageSync("historyArr",historyArr);
						
						
					}
				})
			}
		}
	}
</script>

<style lang="scss">
.detail{
	padding:50rpx 30rpx;
	.title{
		font-size: 50rpx;
		line-height: 1.6em;
	}
	.info{
		padding:0 30rpx;
		margin:50rpx 0;
		height: 80rpx;
		background: #f6f6f6;
		display: flex;
		justify-content: space-between;
		align-items: center;
		font-size: 22rpx;
		color:#888;
	}
	
}
</style>
