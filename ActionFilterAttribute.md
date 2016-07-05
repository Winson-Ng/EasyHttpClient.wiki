### Allow you intercept the method invocation action,
Usage for example caching, logging. 
    
    public class ActionFilterAttribute
    {
        int Order { get; set; }

        Task<IHttpResult> ActionInvoke(ActionContext context, Func<Task<IHttpResult>> continuation)
    }
    
