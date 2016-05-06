yii 模块，controller, action的区分

  在yii2基础模板下，新建了modules文件夹，新建controllers和views文件夹，使用gii在这两个文件夹下，生成了controller和view，然后使用路由，moudule文件夹名称/controllerID, 发现找不到page页。 经过翻阅学习资料，了解到问题发生的原因。
  module在yii框架中的创建，并不是单纯的创建文件夹，需要配置文件。使用gii后，在modules文件夹下生成了一moduleID为名称的文件夹，改文件夹下包含了controller文件夹，views文件夹已经自己定义的module类。而controllers文件夹，生成了DefaultController.php，这就是module使用gii后，文件目录结构的变化。
  在生成文件后，需要将module注册给app，代码yii已经给出。在根目录/config/web.php中，对$config数组，增加下列数组元素，以admin模块为例
    'modules' => [
        'admin' => [
            'class' => 'app\modules\admin\AdminModule',
        ],
    ],


