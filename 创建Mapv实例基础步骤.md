##创建Mapv实例基础步骤


###Step1

**首先在html页中添加map连接和DOM节点**

    <!DOCTYPE html>
	<html>
	<head>
	    <title>create a map</title>
	</head>
	<body>
	
	<div id="map"></div>
	
	 <script type="text/javascript" src="http://api.map.baidu.com/api?v=2.0&ak=1XjLLEhZhQNUzd93EjU5nOGQ"></script>
	 
	</body>
	</html>
	
###Step2

**创建Map实例**

    // 创建Map实例
	var bmap = new BMap.Map('map', {
	    enableMapClick: false,
	    minZoom: 4
	    //vectorMapLevel: 3
	});

	bmap.enableScrollWheelZoom(); // 启用滚轮放大缩小

	bmap.getContainer().style.background = '#081734';
	bmap.setMapStyle({
		styleJson:[]
	});
	// 初始化地图,设置中心点坐标和地图级别
	bmap.centerAndZoom(new BMap.Point(105.403119, 38.028658), 5); 
	
> 以上内容为百度地图调用的基础代码，可以到[百度地图开发平台](http://developer.baidu.com/map/index.php?title=jspopular)学习

###Step3

**添加Mapv js文件**

    <script type="text/javascript" src="http://huiyan-fe.github.io/mapv/dist/Mapv.js"></script>
    
###Step4

**创建Mapv 实例**

    // 创建mapv示例
	var mapv = new Mapv({
	    map: bmap  // 百度地图的map实例
	});
	
	var data=[];
	
	var layer = new Mapv.Layer({
	    //mapv: mapv, // 对应的mapv实例
	    zIndex: 1, // 图层层级
	    dataType: 'point', // 数据类型，点类型
	    data: data, // 数据
	    dataRangeControl: false, // 值阈控件
	    drawType: 'simple', // 展示形式
	    drawOptions: { // 绘制参数
	    	 // 填充颜色
	        fillStyle: 'rgba(200, 200, 50, 1)', 
	        // 描边颜色
	        //strokeStyle: 'rgba(0, 0, 255, 1)',
	        //lineWidth: 4, // 描边宽度
	        shadowColor: 'rgba(255, 255, 255, 1)', // 投影颜色
	        shadowBlur: 35,  // 投影模糊级数
	        globalCompositeOperation: 'lighter', // 颜色叠加方式
	        size: 4 // 半径
	    }
	});
    
    layer.setMapv(mapv);
    

> 实例可以见页面[点数据](http://huiyan-fe.github.io/mapv/examples/point_simple.html)页面原码