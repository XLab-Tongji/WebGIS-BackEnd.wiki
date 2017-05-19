@RequestMapping("/recycle")
/**
     * 项目删除添加到回收站
     */
@RequestMapping(value = "/recycles/{mapId}", method = RequestMethod.POST)
/**
 * 获取回收站内所有地图列表
 */
@RequestMapping(value = "/recycles/{accountId}", method = RequestMethod.GET)
/**
 * 在回收站里删除地图
 */
 @RequestMapping(value = "/recycles/{mapId}", method = RequestMethod.DELETE)
 /**
  * 在回收站中恢复地图
  */
 @RequestMapping(value = "/recover/{mapId}", method = RequestMethod.POST)