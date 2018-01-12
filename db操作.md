> 类似tp5的操作方式
```php
<?php
//实例化db对象
$db=\icf\lib\db::table('token');
//where方法,赋予条件,有多种方式
$db->where(['type' => 1, 'value' => $val]);//多个条件
$db->where('type',1)->where('value',$val);//多个条件
$db->where('type',1)->_or()->where('value',$val);//or 运算,默认为and
$db->where('type',1,'>');//运算符
$db->where("type=1 and value={$val}")//也可以直接输入sql语句
//join方法,联合查询
$db->join(':user','type=user_type','right');//:替换为表前缀
//update方法,更新数据
$db->update(['type'=>2,'value'=>233]);
//delete方法,删除
$db->delete();
//insert方法,插入记录
$db->insert(['type'=>2,'value'=>233]);
//select方法,查询记录,返回记录集
$db->select();
//find方法,返回一条
$db->find();
//count方法,返回查询到的数目
$db->count();
//bind方法,绑定参数
$db->bind('user','emm');
//order方法,排序
$db->order('type');
......
```
## Demo
```php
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