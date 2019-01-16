### 第01课：Spring IoC 初识

**(1) IoC 属于哪种设计模式？**

A. 单例模式  
B. 原型模式  
C. 工厂模式  
D. 适配器模式  

<details stylecolor="red">
    <summary><b><font color="207f06">点击查看答案</font></b></summary>
    <p>答案：C</p>
    <dl>
        <dt></dt>
        <dd></dd>
    </dl>
</details>



**(2) 谈谈你对 Spring IoC 和 DI 的理解，它们有什么区别？**

<details stylecolor=red>
    <summary><b><font color=207f06>点击查看答案</font></b></summary>
    <p>答案：</p>

IoC：Inverse of Control，反转控制的概念，就是将原本在程序中手动创建 UserService 对象的控制权，交由 Spring 框架管理，简单说，就是创建 UserService 对象控制权被反转到了 Spring 框架。

DI：Dependency Injection，依赖注入，在 Spring 框架负责创建 bean 对象时，动态地将依赖对象注入到 bean 组件。

</details>



**(3) 简单谈谈 IoC 容器的原理。**

<details stylecolor=red>
    <summary><b><font color=207f06>点击查看答案</font></b></summary>
    <p>答案：IoC 容器在加载时对 XML 配置文件进行解析，获取所有的 bean 配置，结合 bean 中的信息（实体类、属性），通过反射机制来创建实例化对象并完成成员变量的赋值操作。最后以键值对的形式将创建好的实例化对象存入容器。</p>
    <dl>
        <dt></dt>
        <dd></dd>
    </dl>
</details>



**(4) 实例化对象的 name 值为 <张三>，配置文件中 property 的 value 属性应该配置为\_\_\_\_\_\_ ？**

<details stylecolor=red>
    <summary><b><font color=207f06>点击查看答案</font></b></summary>
    <p>答案：</p>

```
<![CDATA[<张三>]]>
```
<dl>
        <dt></dt>
        <dd></dd>
    </dl>
</details>


**(5) 通过 Student 的运行时的类来获取 IoC 容器中的对象，配置文件中可以配置两个 Student 的实例，这句话正确吗？**

<details stylecolor=red>
    <summary><b><font color=207f06>点击查看答案</font></b></summary>
    <p>答案：错误。</p>

解析：此方法有一个弊端，当 spring.xml 中配置两个 Student 的 bean 时程序报错，因为此时两个 bean 都是由 Student 类生成的，IoC 容器无法将两个 bean 都返回，必须指定一个唯一的 bean，否则会抛出异常。
    <dl>
        <dt></dt>
        <dd></dd>
    </dl>
</details>


