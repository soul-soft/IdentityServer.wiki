对于托管IdentityServer的宿主服务的身份认证，IdentityServer提前注册了一个身份认证方案。

``` C#
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddIdentityServer(o =>
        {
            o.Issuer = "microsoft";
            o.TokenValidations.ValidateScope = true;
            o.TokenValidations.Scope = "api,openid";
        })
        .AddPasswordGrantValidator<PasswordGrantValidator>()
        .AddExtensionGrantValidator<MyExtensionGrantValidator>()
        .AddProfileService<ProfileService>()
        .AddInMemoryStores(setup =>
        {
            setup.AddClients(Config.Clients);
            setup.AddResources(Config.ApiScopes);
            setup.AddResources(Config.IdentityResources);
            setup.AddDeveloperSigningCredentials();          
        });
var app = builder.Build();


app.UseHttpsRedirection();
app.UseIdentityServer();
app.MapControllers()
    .RequireAuthorization(IdentityServerAuthDefaults.PolicyName);//使用identityserver注册的认证方案
app.Run();
```
