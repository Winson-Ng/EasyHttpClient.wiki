`
    
    public class ActionFilterAttribute
    {
        int Order { get; set; }

        Task<IHttpResult> ActionInvoke(ActionContext context, Func<Task<IHttpResult>> continuation)
    }
    
`