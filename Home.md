Welcome to the -api-availability-rooms-check-availability-inventory wiki!
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>比亚迪王朝 - 深圳湛宝促销活动</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Microsoft YaHei", sans-serif;
        }
        
        body {
            background-color: #f8f1e5;
            color: #333;
            line-height: 1.6;
            background-image: linear-gradient(to bottom, #fff, #f8f1e5);
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        /* 头部样式 */
        header {
            background: linear-gradient(to right, #c00, #a00);
            color: #fff;
            padding: 15px 0;
            border-radius: 10px 10px 0 0;
            box-shadow: 0 4px 15px rgba(0,0,0,0.15);
            position: relative;
            overflow: hidden;
        }
        
        .logo-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 30px;
        }
        
        .logo {
            font-size: 32px;
            font-weight: bold;
            color: #ffde59;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.4);
        }
        
        .dealer-name {
            font-size: 24px;
            font-weight: bold;
            color: #fff;
            background: rgba(0,0,0,0.2);
            padding: 8px 15px;
            border-radius: 5px;
        }
        
        /* 主横幅样式 */
        .main-banner {
            background: linear-gradient(to bottom, #c00, #a00);
            color: #fff;
            text-align: center;
            padding: 50px 20px;
            position: relative;
            overflow: hidden;
        }
        
        .main-banner::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-image: 
                radial-gradient(circle at 20% 30%, rgba(255,222,89,0.2) 0%, transparent 20%),
                radial-gradient(circle at 80% 20%, rgba(255,222,89,0.2) 0%, transparent 20%),
                radial-gradient(circle at 40% 70%, rgba(255,222,89,0.2) 0%, transparent 20%),
                radial-gradient(circle at 70% 80%, rgba(255,222,89,0.2) 0%, transparent 20%);
        }
        
        .slogan {
            font-size: 42px;
            font-weight: bold;
            margin-bottom: 15px;
            color: #ffde59;
            text-shadow: 3px 3px 6px rgba(0,0,0,0.6);
            position: relative;
        }
        
        .sub-slogan {
            font-size: 28px;
            margin-bottom: 25px;
            color: #fff;
            position: relative;
            font-weight: bold;
        }
        
        .promo-text {
            font-size: 20px;
            max-width: 800px;
            margin: 0 auto 30px;
            background: rgba(0,0,0,0.3);
            padding: 20px;
            border-radius: 10px;
            border: 2px solid #ffde59;
            position: relative;
        }
        
        /* 内容区域样式 */
        .content {
            background: #fff;
            padding: 40px;
            border-radius: 0 0 10px 10px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
        }
        
        .contact-info {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            margin-bottom: 50px;
            padding: 25px;
            background: #f9f9f9;
            border-radius: 10px;
            border: 2px dashed #c00;
        }
        
        .contact-item {
            text-align: center;
            margin: 15px;
            flex: 1;
            min-width: 300px;
        }
        
        .contact-item h3 {
            color: #c00;
            margin-bottom: 15px;
            font-size: 22px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .contact-item h3 i {
            margin-right: 10px;
        }
        
        .contact-item p {
            font-size: 20px;
            font-weight: bold;
            color: #333;
        }
        
        /* 按钮区域样式 */
        .action-buttons {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 25px;
        }
        
        .btn {
            flex: 1;
            min-width: 280px;
            padding: 25px;
            border: none;
            border-radius: 12px;
            font-size: 22px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            text-align: center;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }
        
        .btn::before {
            content: "";
            position: absolute;
            top: -10px;
            left: -10px;
            right: -10px;
            bottom: -10px;
            background: linear-gradient(45deg, rgba(255,255,255,0.2), transparent, rgba(255,255,255,0.2));
            transform: translateX(-100%);
            transition: transform 0.6s ease;
        }
        
        .btn:hover::before {
            transform: translateX(100%);
        }
        
        .btn-signup {
            background: linear-gradient(to bottom, #c00, #a00);
            color: #ffde59;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        .btn-gift {
            background: linear-gradient(to bottom, #ffde59, #e6c851);
            color: #c00;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        .btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.3);
        }
        
        .btn:active {
            transform: translateY(0);
        }
        
        .btn-icon {
            font-size: 36px;
            margin-bottom: 15px;
        }
        
        footer {
            text-align: center;
            padding: 30px;
            color: #666;
            font-size: 16px;
            margin-top: 30px;
        }
        
        .car-display {
            display: flex;
            justify-content: center;
            margin: 30px 0;
            flex-wrap: wrap;
            gap: 20px;
        }
        
        .car-model {
            width: 180px;
            height: 120px;
            background: linear-gradient(to bottom, #ddd, #eee);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #c00;
            font-weight: bold;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        /* 响应式设计 */
        @media (max-width: 768px) {
            .slogan {
                font-size: 32px;
            }
            
            .sub-slogan {
                font-size: 22px;
            }
            
            .btn {
                min-width: 100%;
            }
            
            .action-buttons {
                flex-direction: column;
            }
            
            .contact-item {
                min-width: 100%;
            }
            
            .logo {
                font-size: 24px;
            }
            
            .dealer-name {
                font-size: 18px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="logo-container">
                <div class="logo">BYD 王朝</div>
                <div class="dealer-name">深圳湛宝</div>
            </div>
        </header>
        
        <div class="main-banner">
            <h1 class="slogan">焕新启程 "价"驭未来</h1>
            <h2 class="sub-slogan">王朝比亚迪华南首家6S店升级狂欢GO深圳湛宝</h2>
            <p class="promo-text">限时优惠，尊享礼遇！现在参与活动，即可享受多重好礼和超值购车优惠</p>
            
            <div class="car-display">
                <div class="car-model">汉</div>
                <div class="car-model">唐</div>
                <div class="car-model">宋</div>
                <div class="car-model">秦</div>
                <div class="car-model">元</div>
            </div>
        </div>
        
        <div class="content">
            <div class="contact-info">
                <div class="contact-item">
                    <h3><i class="fas fa-phone"></i> 咨询电话</h3>
                    <p>0755-89738666</p>
                </div>
                <div class="contact-item">
                    <h3><i class="fas fa-map-marker-alt"></i> 门店地址</h3>
                    <p>深圳市龙岗区信义汽车城8号</p>
                </div>
            </div>
            
            <div class="action-buttons">
                <button class="btn btn-signup">
                    <span class="btn-icon"><i class="fas fa-edit"></i></span>
                    <span>立即报名参与活动</span>
                </button>
                <button class="btn btn-gift">
                    <span class="btn-icon"><i class="fas fa-gift"></i></span>
                    <span>福利礼包一</span>
                </button>
                <button class="btn btn-gift">
                    <span class="btn-icon"><i class="fas fa-gift"></i></span>
                    <span>福利礼包二</span>
                </button>
            </div>
        </div>
        
        <footer>
            <p>© 2023 比亚迪王朝 深圳湛宝店 版权所有</p>
        </footer>
    </div>

    <script>
        // 为按钮添加点击事件
        document.querySelector('.btn-signup').addEventListener('click', function() {
            alert('感谢您的参与！请填写报名信息，我们的顾问将尽快联系您。');
        });
        
        document.querySelectorAll('.btn-gift').forEach(function(btn, index) {
            btn.addEventListener('click', function() {
                alert('您已成功领取福利礼包 ' + (index + 1) + '！详情请咨询我们的销售顾问。');
            });
        });
        
        // 添加简单的动画效果
        document.querySelectorAll('.btn').forEach(btn => {
            btn.addEventListener('mouseover', function() {
                this.style.transform = 'translateY(-5px)';
            });
            
            btn.addEventListener('mouseout', function() {
                this.style.transform = 'translateY(0)';
            });
        });
    </script>
</body>
</html>