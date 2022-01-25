
## IScope

代指资源的范围

## IIdentityScope

身份资源范围，派生自IScope

## IApiScope

api资源范围，派生自IScope，用于给api进行分组

## IApiResource

用于表示api资源,如：订单api，物流api。当access_token的类型为reference时才需要定义IApiResource

## IIdentityResource

用于表示身份资源，如：实名信息，地址信息。IIdentityResource本身也是IIdentityScope，即scope

## 总结

1. IApiResource和IIdentityResource都表示idenityserver服务器资源，一个代表身份资源，一个代表api资源,都可以授予claimType。
2. IIdentityResource代表一个身份资源，同时也是一个IIdentityScope，即IScope。
3. IApiScope用于给IApiResource分组，同时IApiScope是一个IScope
4. IApiResource代表一个api资源，可以通过IApiScope对IApiResource进行分组，IApiScope和IApiResource是多对多的关系。

## 案例

``` C#
new ApiScope("api")
{
    UserClaims = new string[]{ JwtClaimTypes.Role}
}
```
> 定义一个apiscope,授予role的claim的许可

``` C#
new IdentityResource("openid")
{
    UserClaims = new string[]
    {
        JwtClaimTypes.Subject
    }
}
```
> 定义一个身份资源，同时也定义了一个scope，并授予sub的claim的许可

``` C#
 new Client("client")
 {
     AllowedGrantTypes = new []
     {
         "myGrant",GrantTypes.Password
     },
     ClientSecrets = new ISecret[]
     {
         new Secret("secret".Sha512())
     },
     //AccessTokenType=AccessTokenType.Reference,
     AllowedScopes = new[]
     {
         "api",
         "openid",
     }
 }
```
> 定义一个客户端，授予api和openid两个scope





