# 密码验证：IResourceOwnerCredentialRequestValidator

## 案例

```C#
public class ResourceOwnerCredentialRequestValidator : IResourceOwnerCredentialRequestValidator
{
    private IUserRepository _userRepository
    
    public ResourceOwnerCredentialRequestValidator(IUserRepository userRepository)
    {
        _userRepository = userRepository;
    }
   
    public Task<ResourceOwnerCredentialValidationResult> ValidateAsync(ResourceOwnerCredentialValidationRequest context)
    {
        var flag = await _userRepository.ValidateCredentialAsync(context.Username,context.Password);
        if (!flag)
        {
            throw new ValidationException(OpenIdConnectValidationErrors.InvalidGrant, "用户名或密码错误")           
        }
        //返回的claim，稍后在IProfileService中可以使用，验证器不负责签发claim
        return new ResourceOwnerCredentialValidationResult("10");
    }
}
```

