# 热部署实现如图  

![image](https://user-images.githubusercontent.com/34331065/56550241-adc06b00-65b7-11e9-8ce1-b61fe3253816.png)

# 热启动

打开server.xml,找到
```
<Context docBase="kt" path="/kt" reloadable="true" source="org.eclipse.jst.j2ee.server:kt"/></Host>
```
这行代码，在你部署新项目的时候，docBase和source会随着改变，现在还是热部署的状态，这样每次更改class文件都会自动的去编译，比较耗时，接下来我们更改一下配置：  
```
<Context docBase="kt" path="/kt" reloadable="false" crossContext="true" source="org.eclipse.jst.j2ee.server:kt"/></Host>
```
 这里将reloadable改为false,添加crossContext="true"，这样就能进行 热启动 了，注意：**_需要用debug启动_**

不过我们需要在每次部署新项目的时候，重新去更改这个配置，我们可以观察每次部署新项目的时候，server.xml这个文件的动态变化，设置完成之后如果启动项目热加载并没有生效，那么勾选eclipse-->project-->Build Automatically，加上自动编译。

下面附上每个属性的含义  
> 1. path 指出你的访问路  
> 2. docBase指出你的存放路径  
> 3. debug 为设定debug的等级0提供最少的信息,9提供最多的信息  
> 4. reloadable=true时 当web.xml或者class有改动的时候都会自动重新加载不需要从新启动服务  
> 5. crosscontext="true"表示配置的不同context共享一个session（可以不配置）  
