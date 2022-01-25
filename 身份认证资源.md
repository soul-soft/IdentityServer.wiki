
## IScope

代指资源的范围

## IIdentityScope

身份资源范围，派生自IScope

## IApiScope

api资源范围，派生自IScope，用于给api进行分组

## IApiResource

用于表示api资源,如：订单api，物流api

## IIdentityResource

用于表示身份资源，如：实名信息，地址信息。IIdentityResource本身也是IIdentityScope，即scope

## 总结
IApiResource和IIdentityResource都表示idenityserver服务器资源，一个代表身份资源，一个代表api资源。



