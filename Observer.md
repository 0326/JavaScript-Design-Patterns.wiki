## 观察者模式（Observer）
观察者模式又叫发布者-订阅者模式（publisher-subscriber）。

### 简介
通过对程序中的某些对象的状态进行监听，在其发生改变时能得到通知。
就好比博客订阅一样。当发布者在自己的博客上发表了新的文章后，订阅者都会收到邮件通知。

### 构建模型
1. 该模式中有发布者和订阅者两类角色；
2. 订阅者可以订阅和退订；
3. 订阅者可以接收。接收的方式有两种，第一种是订阅者主动拉取，第二种是发布者主动推送；
4. 发布者可以投放。投放的方式有两种，第一种是由自己主动推送，第二种是让订阅者自己拉取。

该模型很好理解，就好比在网上买东西一样。你可以订阅物流邮件提醒，也可以取消提醒。东西到了之后你可以自己主动去快递店领取，也可以让快递员直接给你送过来。

### 实现
```javascript
// 发布者构造函数
function Publisher() {
    this.subscribers = [];
}

// 发布者投放功能
Publisher.prototype.deliver = function(data) {
    this.subscribers.forEach(function(subscriber, index, subscribers) {
        subscriber.callback(data);
    });
    return this;  // 返回this，方便链式调用
}

// 订阅者构造函数
function Subscriber(name) {
    this.name = name; 
    // 获取到订阅者数据的回调函数
    this.callback = function(data) {
        console.log(this.name + '收到了' + data);
    }
}

// 订阅者订阅方法
Subscriber.prototype.subscribe = function(publisher) {
    var subscribers = publisher.subscribers;
    // 如果订阅者之前没有订阅过，才将其加入到发布者的订阅者列表
    if(subscribers.indexOf(this) === -1){
        subscribers.push(this);
    }
    return this;
}

// 订阅者取消订阅方法
Subscriber.prototype.unsubscribe = function(publisher) {
    var subscribers = publisher.subscribers;
    var index = subscribers.indexOf(this);
    if(index >= 0){
        subscribers.splice(index,1);
    }
    return this;
}

```

### 使用
```javascript
var bloger = new Publisher;
var reader1 = new Subscriber('Alice');
var reader2 = new Subscriber('Bob');
var reader3 = new Subscriber('Crystal');

// reader1 关注了博主
reader1.subscribe(bloger);
// 博主写了一篇文章,并推送给reader1
bloger.deliver('<<JavaScript 设计模式>>');

// reader2,3也专注了博主
reader2.subscribe(bloger);
reader3.subscribe(bloger);
// 博主又写了一篇文章，推送给reader1,2,3
bloger.deliver('<<JavaScript 语言精粹>>');

// reader1 取消关注了
reader1.unsubscribe(bloger);
// 博主又写了一篇文章,此时只能推送给reader2,3
bloger.deliver('<<JavaScript 权威指南>>');
```
以上只实现了Publisher主动推送，未实现Subscriber主动获取。
