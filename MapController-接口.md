* 新建地图接口 
  * URL: /map/maps
  * Method: POST
  * Param: 
    * @param webMapInfo
   
* 删除图层接口
  * URL: /map/maps/id
  * Method: DELETE
  * Param: 
    * @param mapId
   
* 更新地图接口
  * URL: /map/maps/id
  * Method: PATCH
  * Param: 
    * @param webMapInfo

* 获取地图信息接口
  * URL: /map/maps/id
  * Method: GET
  * Param: 
    * @param mapId

* 根据账户ID及当前文件夹ID获取所有创建地图接口
  * URL: /map/maps/accountidandfolderid
  * Method: GET
  * Param: 
    * @param accountId
    * @param folderId