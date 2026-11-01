 以下是该库中的核心操作的演示

    #include "ejson.h"
    using namespace ejson;

    int main
    {
        //1.json文件创建与打开
        jsonfile test("./test.json");//该路径没有文件时自动创建只有一个null的文件
        //此时，test.json:
        //null
    
         //2.json文件访问与写入操作

         //(1)写入对象
         jsonvalue root=tem.GetRootValue();//获取root的jsonvalue
         root<<EOBJECT;//往root的jsonvalue中写入空的对象
         //此时，test.json:
         //{}

         //(2)对象写入键值对
         root<<NPAIR("hello");//现在root变成了空对象，往空对象中插入新键值对，键为"hello"
         //此时，test.json:
         //{"hello":null}

         //(3)键值对写入字符串
         root["hello"]<<" ejson!";//往对象中键为hello的键值对上写入
         //此时，test.json:
         //{"hello":" ejson!"}

         //(4)键值对写入数组
         root["hello"]<<EARRAY;//往root的jsonvalue中写入空的数组
         //此时，test.json:
         //{"hello":[]}

         //(5)数组写入数字键值对
         root["hello"]<<NIPAIR;//往键为hello的键值对的v部分，也就是数组中插入一个新的数字键值对(也就是尾插一个节点)
         //此时，test.json:
         //{"hello":[null]}

         //(5)数组数字键为1的键值对处写入一个对象
         //注意数组索引是从1开始
         root["hello"][1]<<EOBJECT;
         //此时，test.json:
         //{"hello":[{}]}

         //3.json文件删除操作
         //第一种选择
    
         //(1)删除某个字段
         //此时，test.json:
         //{"hello":[{}]}
         //root["hello"][1]<<DELETE;//选择对应结构删除即可，比如这里直接把数组里面的对象删了
         //此时，test.json:
         //{"hello":[]}

         //第2种选择

         //(2)删除一部分结构
         //此时，test.json:
         //{"hello":[{}]}
         //root["hello"]<<DELETE;//选择对应结构删除即可，比如这里直接把对象中里面的唯一键值对删了
         //此时，test.json:
         //{}

         //4.遍历json文件
         //(1)遍历对象以及类型识别
         root<<NPAIR("xiaoming");//插入键为"xiaoming"的新键值对 
         root["hello"]<<" ejson!";//往对象中键为hello的键值对上写入
         //此时，test.json:
         //{"hello":" ejson !","xiaoming": null}

         //struct pair
         //{
         //    std::string k;
         //    jsonvalue v;
         //
         //}
         for(ejson::pair kv;root.Pairs(kv.k,kv.v);)//在for循环中定义变量ejosn::pair,ejosn::pair的定义如上
         {
              //每次root.Pairs调用时如果该对象还有键值对则会把对应的键和值写入到std::pair中，如果遍历到对象的末尾则返回false退出for循环
          
              //enum vtype
              /*{
	           INT,//整数
	           FLOAT,//浮点
	           STRING,//字符串
	           ARRAY,//数组
	           OBJECT,//对象
	           PAIR,//键值对
	           NUL,//空值
	
              };*/

              if (kv.v.GetVType() == NUL)//通过接口判断类型，类型定义如上
              {
		   printf("我获取了一个空值,键为%s\n", kv.k.c_str());
              }
              else if (kv.v.GetVType() == STRING)
              {
		   std::string a;
		   kv.v >> a;
		   printf("我获取了一个字符串:%s,键为%s\n", a.c_str(), kv.k.c_str());
              }


         }
         //最终打印结果：
         //我获取了一个空值,键为xiaoming
         //我获取了一个字符串: ejosn!,键为hello

         //(2)遍历数组 
         root["hello"]<<EARRAY;
         root["hello"]<<NIPAIR;
         root["hello"]<<NIPAIR;
         root["hello"][2]<<"orange";
         //此时，test.json:
         //{"hello":[null,"orange"],"xiaoming": null}

         //struct ipair
         //{
         //    int k;
         //    jsonvalue v;
         //
         //}
         for(ejson::ipair kv;root["hello"].IPairs(kv.k,kv.v);)//在for循环中定义变量ejosn::ipair,ejosn::ipair的定义如上
         {
            //每次root.IPairs调用时如果该对象还有键值对则会把对应的键和值写入到std::ipair中，如果遍历到对象的末尾则返回false退出for循环
          

            if (kv2.v.GetVType() == NUL)
            {
	         printf("我获取了一个空值,键为%d\n", kv.k);
            }
            else if (kv2.v.GetVType() == STRING)
            {
	         std::string a;
	         kv2.v >> a;
	         printf("我获取了一个字符串:%s,键为%d\n", a.c_str(), kv.k);
            }


         }
         //最终打印结果：
         //我获取了一个空值,键为1
         //我获取了一个字符串:orange,键为2
     
         //5.文件保存 
         //当你对josnfile做更改时只是在字符串缓冲区上做操作并没有真正写入到文件，如果想主动写入到文件里你可以主动调一下两类接口
         //root.Flush(); or root["hello"].Flush();...
         //test.Flush();
         //以上两类接口都是让底层公用的唯一文件缓冲区刷新到文件上

     
    
         return 0;//jsonfile是RAII的，在对象生命周期结束时自动会把更改的内容写入到文件中
    }