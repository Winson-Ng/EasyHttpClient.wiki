Code
...
    
    [AttributeUsage(AttributeTargets.Method, AllowMultiple = false)]
    public class ActionFilterAttribute : Attribute, IActionFilter
    {
        public int Order { get; set; }

        public virtual Task<IHttpResult> ActionInvoke(ActionContext context, Func<Task<IHttpResult>> continuation)
        {
            return continuation();
        }
    }
    
...