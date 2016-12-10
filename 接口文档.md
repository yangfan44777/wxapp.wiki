# 接口

## 店铺
> 获取店铺信息

    query Store(id: 店铺id) {
         id, //店铺唯一标识
         name, //店铺名称
         description, //店铺描述
         logo(size: logo尺寸) //店铺logo
    }

## 商品
> 获取商品信息

    query Commodity(id: 商品id) {
        id, //商品唯一标识
        name, //商品名称
        description, //商品描述
        pic(size: logo尺寸) //商品图片,
        //商品评论
        comments {
            //评论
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
> 获取商品列表

    query CommodityList(sortBy: 排序方式, limit: 返回多少, pn: 第几页) {
        //商品列表
        commodities {
            //Commodity中的所有字段
        }
    }

## 订单
> 获取订单信息

    query Order(id: 订单id) {
        id, //订单id
        date, //下单时间
        commodities {
            id, //商品id
            name, //名称
            description, //描述
            pic, //商品缩略图
            price, //购买价格
            state //商品状态(待发货、已发货、已签收)
        }
    }

> 取消订单

    //TODO
## 用户信息
> 获取用户信息

    //TODO

> 修改用户信息

    //TODO
## 购物车
> 获取购物车内容

    //TODO