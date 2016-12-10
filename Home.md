# 接口

## 店铺
> 根据店铺id获取店铺信息

    query Store(id: 店铺id) {
         id, //店铺唯一标识
         name, //店铺名称
         description, //店铺描述
         logo(size: logo尺寸) //店铺logo
    }

> 修改店铺信息

## 商品
> 根据id获取商品信息

    query Commodity(id: 商品id) {
        id, //商品唯一标识
        name, //商品名称
        description, //商品描述
        pic(size: logo尺寸) //商品图片,
        comments {
            user {
                id,
                nick_name,
                head_pic
            },
            content,
            reply
        }
    }

## 商品列表
## 订单
## 用户信息
## 购物车