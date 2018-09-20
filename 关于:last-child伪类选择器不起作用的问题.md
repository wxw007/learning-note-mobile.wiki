```
      p{
            font-size: 30px;
            color: #999;
        }
        p:last-child{
        color: #f00;

        }
```

```
    <div>
        <p>123456</p>
        <p>123456</p>
    </div>
```
直接暴露在body下的元素选择器会失效, 把需要用到伪类选择器的列表用一个容器包起来就行