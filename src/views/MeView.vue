<template>
    <div class="me">
        <div class="profile-card">
            <div class="banner">
                <img class="banner-img" src="@/assets/images/card2.jpg" alt="">
                <div class="banner-mask"></div>

                <!-- 个人资料 -->
                <div class="profile-main">
                    <RouterLink to="/profile" class="avatar-link">
                        <img class="avatar" src="@/assets/images/avatar.jpg" alt="">
                    </RouterLink>     

                <div class="profile-info">
                    <h2 class="username">Xuning Yang</h2>
                    <p class="bio">在圆圆的地球上扁扁的生活</p>
                    <p class="meta">
                        <i class="iconfont icon-address"></i>
                        IP: 中国
                    </p>
                </div>
            </div>
            </div>

            <div class="profile-stats">
                <div class="stat">
                    <strong>{{ myArticles.length }}</strong>
                    <span>发布文章</span>
                </div>
                <div class="stat">
                    <strong>{{ likeTotal }}</strong>
                    <span>获赞数</span>
                </div>
                <div class="stat">
                    <strong>0</strong>
                    <span>粉丝</span>
                </div>


                <RouterLink to="/profile" class="edit-button">编辑资料</RouterLink>
            </div>
        </div>
        <div class="content-card">
                <div class="profile-nav">
                    <div class="nav-item" :class="{ 'is-active': current === '我的文章' }" @click="current = '我的文章'">
                        <span>我的文章</span>
                    </div>
                    <div class="nav-item" :class="{ 'is-active': current === '喜欢' }" @click="current = '喜欢'">
                        <span>喜欢</span>
                    </div>
                </div>
                <!-- 文章列表 -->
                <div class="card-grid card-grid--3">
                    <ArticleCard v-for="a in myArticles" :key="a.id" :article="a" />
                </div>
        </div>
    </div>
</template>

<script setup>
    import ArticleCard from '@/components/blog/ArticleCard.vue' 
    import { ref, computed } from 'vue'
    import { articles } from '@/data/articles'

    const current = ref('我的文章')
    // 筛选出当前用户的文章
    const myArticles = computed(() =>
        articles.filter(a => a.author === 'Xuning Yang')
    )
    // 计算当前用户文章的总获赞数
    const likeTotal = computed(() =>
    myArticles.value.reduce((sum, a) => sum + (a.likes || 0), 0)
)
</script>

<style scoped>
    .me{
        display: flex;
        flex-direction: column;
        gap: 20px;
        margin: 20px auto;
        padding: 10px 28px;
        max-width: 1480px;
    }
    /* 个人资料卡 */
    .profile-card{
        overflow: hidden;           
        background-color: #ffffff;
        border: 1px solid #eceef2;
        border-radius: 16px;
        box-shadow: 0 2px 8px rgba(16, 24, 40, .04);
    }

    .banner{
        position: relative;
        height: 240px;
    }

    .banner-img{
        display: block;
        width: 100%;
        height: 100%;
        object-fit: cover;
    }
    /* 遮罩 */
    .banner-mask{
        position: absolute;
        inset: 0;
        background: linear-gradient(
            180deg,
            rgba(10, 18, 28, .05) 0%,
            rgba(10, 18, 28, .35) 55%,
            rgba(10, 18, 28, .7) 100%
        );
    }
    .profile-main{
        position: absolute;
        left: 32px;
        bottom: 26px;
        z-index: 2;

        display: flex;
        align-items: center;
        gap: 20px;
    }

    .avatar-link{
        display: block;
        flex-shrink: 0;
        line-height: 0;   
    }
    .avatar{
        flex-shrink: 0;
        width: 100px;
        height: 100px;
        border: 4px solid #ffffff;
        border-radius: 50%;
        object-fit: cover;
    }

    .username{
        margin: 0 0 8px;
        font-size: 24px;
        font-weight: 700;
        color: #ffffff;
        text-shadow: 0 2px 10px rgba(0, 0, 0, .35);
    }

    .bio{
        margin: 0 0 6px;
        font-size: 13.5px;
        color: rgba(255, 255, 255, .9);
        text-shadow: 0 1px 6px rgba(0, 0, 0, .3);
    }

    .meta{
        display: inline-flex;
        align-items: center;
        gap: 5px;
        margin: 0;
        font-size: 14px;
        color: rgba(255, 255, 255, .75);
        text-shadow: 0 1px 6px rgba(0, 0, 0, .3);
    }
    .meta i{
        font-size: 14px;
        opacity: .85;
        color: #ffffff;
    }

    /* 个人资料统计 */
    .profile-stats{
        display: flex;
        align-items: center;
        gap: 40px;
        padding: 18px 32px;
        border-top: 1px solid #f0f2f6;
    }

    .stat{
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 2px;
        flex-shrink: 0;
    }

    /* 统计项之间加竖线 */
    .stat + .stat{
        padding-left: 40px;
        border-left: 1px solid #f0f2f6;
    }

    .stat strong{
        font-size: 22px;
        font-weight: 700;
        line-height: 1.2;
        color: #1c2128;
        white-space: nowrap;
    }

    .stat span{
        font-size: 12.5px;
        color: #9aa3ad;
        white-space: nowrap;
    }

    .edit-button{
        display: inline-flex;
        align-items: center;
        margin-left: auto;
        height: 36px;
        padding: 0 18px;
        border: 1px solid #e4e8ef;
        border-radius: 999px;
        background-color: #ffffff;
        color: #4a5260;
        font-size: 13.5px;
        transition: border-color .2s, color .2s;
    }

    .edit-button:hover{
        border-color: #2b78cc;
        color: #2b78cc;
    }
    /* 我的文章 */
    .content-card{
        padding: 4px 24px 28px;
        background-color: #ffffff;
        border-radius: 16px;
    }

    /* 标签页 */
    .profile-nav{
        display: flex;
        gap: 28px;
        margin-bottom: 20px;
        border-bottom: 1px solid #f0f2f6;
    }

    .nav-item{
        position: relative;
        padding: 16px 0;
        color: #6b7480;
        font-size: 15px;
        cursor: pointer;
        transition: color .2s;
    }

    .nav-item:hover{
        color: #1c2128;
    }

    .nav-item.is-active{
        color: #1c2128;
        font-weight: 600;
    }

    .nav-item.is-active::after{
        content: '';
        position: absolute;
        left: 0;
        right: 0;
        bottom: 4px;
        height: 2px;
        border-radius: 2px 2px 0 0;
        background-color: #2b78cc;
    }

    @media (max-width: 767px){
        .profile-stats{
            flex-wrap: wrap;          
            gap: 16px 24px;
            padding: 16px 20px;
        }

        .stat + .stat{
            padding-left: 24px;      
        }

        .edit-button{
            flex: 1 0 100%;           
            margin-left: 0;
            justify-content: center;
        }
    }
</style>