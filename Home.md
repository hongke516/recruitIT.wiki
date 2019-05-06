api调试记录 【5/6】
=============
名企专区 职位精选 金币投票 论坛 人才简历 我的--完善简历

***

【ok】
1. https://headhunter.pinecc.cn/api/User/updateUserInfo.html 【但是返回city_code为null，city_name为null】
1. https://headhunter.pinecc.cn/api/Work/lineList.html
1. https://headhunter.pinecc.cn/api/Company/companyList.html 【规模选择和不限结果不一制，scale为3 scale为其他都查不出来】
1. https://headhunter.pinecc.cn/api/Company/companyInfo.html
1. https://headhunter.pinecc.cn/api/Work/workList.html
1. https://headhunter.pinecc.cn/api/Topic/topicList.html
1. https://headhunter.pinecc.cn/api/Post/getPostList.html
1. https://headhunter.pinecc.cn/api/Project/myProjectList.html
1. https://headhunter.pinecc.cn/api/Resume/resumeDetail.html
1. https://headhunter.pinecc.cn/api/Resume/resumeFillBasic.html 【birthday无法保存】
1. 
1. 



【error】
1. 【u】https://headhunter.pinecc.cn/api/Addr/prov2CityList.html【p】city_code: null
sess_key: "4uRxVgQ2v_A53TLe"【r】[8] ErrorException in Addr.php line 142
未定义数组索引: prov_code
1. 【u】https://headhunter.pinecc.cn/api/Project/projectList.html 【p】city_code: null
district_code: ""
job_experience: ""
max_salary: "444"|444 加上这个参数有问题
mini_salary: "344555"|555
nature: ""
page: 1
page_size: 10
sess_key: "4uRxVgQ2v_A53TLe"【r】PDOException in Connection.php line 390
SQLSTATE[42S22]: Column not found: 1054 Unknown column 'j.min_salary' in 'where clause'
1. 【u】https://headhunter.pinecc.cn/api/Resume/resumeList.html【p】city_code: null
page: 1
page_size: 20
sess_key: "4uRxVgQ2v_A53TLe"
sort: 1【r】ErrorException in Resume.php line 432
未定义数组索引:
1. 【u】https://headhunter.pinecc.cn/api/Company/CollectCompanyList.html【p】page: 1
page_size: 99999
sess_key: "4uRxVgQ2v_A53TLe"【r】[0] HttpException in App.php line 608
方法不存在:app\api\controller\Company->collectcompanylist()
1. 【u】https://headhunter.pinecc.cn/api/Addr/chooseDistrict.html【p】lat: 30.18534
lng: 120.26457
sess_key: "4uRxVgQ2v_A53TLe"【r】 ErrorException in Addr.php line 72
未定义数组索引: sess_key
1. 

api 调试记录 【2019-5-5】
==============
 首页，项目详情，岗位详情
## 【ok】
1. https://headhunter.pinecc.cn/api/Login/login.html
1. https://headhunter.pinecc.cn/api/Project/projectList.html
1. https://headhunter.pinecc.cn/api/Work/workList.html
1. https://headhunter.pinecc.cn/api/Project/projectDetail.html
1. https://headhunter.pinecc.cn/api/Company/companyInfo.html
1. https://headhunter.pinecc.cn/api/Work/workDetail.html
1. https://headhunter.pinecc.cn/api/Project/projectList.html
1. https://headhunter.pinecc.cn/api/Work/workList.html
***
【error】
================
已删除
1. `【u】
> https://headhunter.pinecc.cn/api/User/getUserLocation.html
> 【p】
> lat: 30.18534
> lng: 120.26457
> sess_key: "cOCiro3zGw810yWy"
> 【r】
> bizobj: null
> error_code: 401
> msg: "请登录后操作"
> time: "1557074857"`

2. `【u】
https://headhunter.pinecc.cn/api/User/updateUserInfo.html
【p】
avatar: "https://wx.qlogo.cn/mmopen/vi_32/DYAIOgq83eqeSKEcfBrNtR6LyibomlhiaBiclgvM2BnTsOobdibPsvQAVS4H1rBKKEMO1j13qVcOzg/132"
gender: 1
lat: 30.18534
lng: 120.26457
nickname: "小时候可帅"
sess_key: "cOCiro3zxxxGw810yWy"
【r】
bizobj: null
error_code: 2
msg: "缺少必要的参数"
time: "1557074857"`

 3. `【u】
https://headhunter.pinecc.cn/api/apply/apply.html
【p】
re_project_id: "33"
sess_key: "oqAwEVwFfJI7awvU"
type: 2
【r】
bizobj: null
error_code: 2
msg: "缺少必要的参数"
time: "1557074524`
1. `【u】https://headhunter.pinecc.cn/api/apply/apply.html
【p】re_project_id: "33"
sess_key: "cOCiro3zGw810yWy"
type: 2
【r】bizobj: null
error_code: 2
msg: "缺少必要的参数"
time: "1557075549"`
1. `【u】【p】【r】`
1. `【u】【p】【r】`
1. `【u】【p】【r】`

