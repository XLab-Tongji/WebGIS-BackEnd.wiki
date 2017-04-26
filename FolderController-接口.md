* 新建文件夹接口 
  * URL: /folder/folders
  * Method: POST
  * Param: 
    * @param webFolder
   
* 删除文件夹接口
  * URL: /folder/folders/id
  * Method: DELETE
  * Param: 
    * @param folderId
   
* 更新文件夹接口
  * URL: /folder/folders/id
  * Method: PATCH
  * Param: 
    * @param webFolder

* 获取文件夹信息接口
  * URL: /folder/folders/id
  * Method: GET
  * Param: 
    * @param folderId

* 根据用户账户及上层文件夹信息获取对应的本级文件夹接口
  * URL: /folder/folders/accountidandupperfolder
  * Method: GET
  * Param: 
    * @param accountId
    * @param upperFolder