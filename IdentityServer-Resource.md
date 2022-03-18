## 资源

ApiScope：ApiScope资源，用于给api分组

ApiResource：Api资源，当token的类型为Reference时，需要定义一个ApiResource

IdentityResource：身份资源

资源名称必须唯一，否则会出现意想不到的问题，目前暂未添加验证

## 范围（Scope）

ApiScope：定义一个apiscope，用于给api分组

IdentityResource:定义一个identityScope

## 案例

1. 定义一个ApiScope

   ```C#
   new ApiScope("public-apis")
   {    
       
   }
   ```

2. 定义一个api资源，并放到"public-apis"范围中(ApiScope和ApiResource直接是多对多的关系)

   ```C#
   new ApiResource("order-api")
   {
        Scopes = new string[]
        {
            "public-apis",
        }
   }
   ```

3. 定义一个身份资源，并授予claimType，身份资源同时也是scope资源

   ```C#
   new IdentityResource("openid")
   {
       ClaimTypes = 
       {
           JwtClaimTypes.Subject //允许向拥有改范围的客户端的token签发JwtClaimTypes.Subject类型的Claim
       }
   }
   ```

4. 定义一个客户端

   ```
   new Client
   {
       ClientId = "app",
       AllowedGrantTypes = new []
       {
       	GrantTypes.Password
       },
       AllowedScopes = 
       {
       	"public-apis","openid"
       }
   }
   ```