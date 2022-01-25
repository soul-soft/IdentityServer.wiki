
## 说明
IdentityServer支持的选项

## 启用

``` C#
builder.Services.AddIdentityServer(o =>
     {
          //token中的issuer
          o.Issuer = "microsoft";
          //token验证选项
          o.TokenValidations.ValidateScope = true;
          o.TokenValidations.Scope = "api,openid";
     });
```


