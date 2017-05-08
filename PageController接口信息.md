* 新建分页接口
  * URL: /page/pages
  * Method:POST
  * Param
     * @param webPage
 
* 删除分页接口
  * URL: /page/pages/id
  * Method: DELETE
  * Param: 
    * @param pageId
   
* 更新分页接口
  * URL: /page/pages/id
  * Method: PATCH
  * Param: 
    * @param webPage

* 获取分页信息接口
  * URL: /page/pages/id
  * Method: GET
  * Param: 
    * @param pageId

* 根据用户账户及上一张分页信息获取对应的本张分页接口
  * URL: /page/pages/accountidandpreviouspage
  * Method: GET
  * Param: 
    * @param accountId
    * @param previousPage