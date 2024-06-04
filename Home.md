<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>合并链接导航页</title>
    <style>
        iframe {
            width: 100%; height: 600px; border: none;
        }
    </style>
    <script>
        function navigateToSecondLink() {
            // 用户点击后，跳转到第二个链接
            window.location.href = 'https://apimobile.meituan.com/qrcode/rebate?code=14141137834215';
        }
    </script>
</head>
<body>
    <!-- 假设第一个链接允许iframe嵌入 -->
    <iframe src="https://cube.meituan.com/cube/block/63725de7fd28/277709/index.html?_refluxos=a10" onload="setTimeout(navigateToSecondLink, 5000);"></iframe>
    <!-- 或者使用一个手动触发的按钮 -->
    <!-- <button onclick="navigateToSecondLink()">点击跳转到第二步</button> -->
    <p>若页面未自动跳转，请点击<a href="https://apimobile.meituan.com/qrcode/rebate?code=14141137834215">此处</a>继续。</p>
    <script>
        // 如果希望在iframe加载完成一定时间后自动跳转，可以启用以下代码段
        // 注意：这可能不是最佳用户体验，且可能不适用于所有场景
        // setTimeout(navigateToSecondLink, 5000); // 5秒后自动跳转
    </script>
</body>
</html>
