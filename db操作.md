> 类似tp5的操作方式
```
<?php
//实例化db对象
$db=\icf\lib\db::table('token');
//where方法,赋予条件,有多种方式
$db->where(['type' => 1, 'value' => $val]);//多个条件
$db->where('type',1)->where('value',$val);//多个条件
$db->where('type',1)->_or()->where('value',$val);//or 运算,默认为and
$db->where('type',1,'>');//运算符
$db->where("type=1 and value={$val}")//也可以直接输入sql语句
//update方法,更新数据
$db->update(['type'=>2,'value'=>233]);
//delete方法,删除
$db->delete();
//insert方法,插入记录
$db->insert(['type'=>2,'value'=>233]);
```
## Demo
```
<?php
namespace app\index\model;
use icf\lib\db;
class user {
    private $user = [];

    public function __construct($uid) {
        //从数据库中读取数据
        $this->user = db::table('user')->where('uid', $uid)->find();
    }

    public function getUserMsg() {
        return "uid:{$this->user['uid']} username:{$this->user['username']}";
    }
}
```