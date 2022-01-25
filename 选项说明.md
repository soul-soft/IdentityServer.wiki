
## 说明
IdentityServer支持的选项

## 启用

``` C#
builder.Services.AddIdentityServer(o =>
     {
          o.Issuer = "microsoft";
          o.TokenValidations.ValidateScope = true;
          o.TokenValidations.Scope = "api,openid";
     });
```


