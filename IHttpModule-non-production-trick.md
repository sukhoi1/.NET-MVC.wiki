>   < system.webServer >
>
>     < modules >
>
>       < add name="ControllerTrick" type="Global.Modules.ControllerTrickModule" />
>       < add name="CustomHttp" type="Global.Modules.CustomHttpModule" />
>
>     </ modules >
>
>     < validation validateIntegratedModeConfiguration="false" />
>
>   </ system.webServer >

***

> @{
>     ViewBag.Title = "Module";
>     Layout = null;
> }
>
> < h2 >Let's avoid markup generation from controller: "@Model". :)</ h2 >

***

>     public class CustomHttpModule : IHttpModule
>     {
>         private Stopwatch _timer;
>         public void Init(HttpApplication context)
>         {
>             context.BeginRequest += HandledEvent;
>             context.EndRequest += HandledEvent;
>         }

>         private void HandledEvent(object src, EventArgs args)
>         {
>             HttpContext ctx = System.Web.HttpContext.Current;
>             if (ctx.CurrentNotification == RequestNotification.BeginRequest)
>             {
>                 _timer = Stopwatch.StartNew();
>             }
>             else
>             {
>                 ctx.Response.Write(GetHtmlFromPartial("Hello, world"));
>             }
>         }

>         private string GetHtmlFromPartial(object model)
>         {
>             return $"<h2>Some hardcoded :( html string with model: {model}.</h2>";
>         }

>         public void Dispose()
>         {
>             //throw new System.NotImplementedException();
>         }
>     }

***

>     /* Controller is added for Partial binding to aviod html generation from code */
>     public class ControllerTrickModule : Controller, IHttpModule
>     {
>         private Stopwatch _timer;
>         public void Init(HttpApplication context)
>         {
>             context.BeginRequest += HandledEvent;
>             context.EndRequest += HandledEvent;
>         }

>         private void HandledEvent(object src, EventArgs args)
>         {
>             HttpContext ctx = System.Web.HttpContext.Current;
>             if (ctx.CurrentNotification == RequestNotification.BeginRequest)
>             {
>                 _timer = Stopwatch.StartNew();
>             }
>             else
>             {
>                 ctx.Response.Write(GetHtmlFromPartial("Hello, world."));
>             }
>         }

>         private string GetHtmlFromPartial(object model)
>         {
>             return PartialView("Partial/Module", model).RenderToString();
>         }

>         public new void Dispose()
>         {
>             base.Dispose();
>             //throw new System.NotImplementedException();
>         }
>     }

***

>     public static class ViewExtensions
>     {
>         public static string RenderToString(this PartialViewResult partialView)
>         {
>             var httpContext = HttpContext.Current;

>             var x = httpContext.Request.RequestContext.RouteData.Values["controller"];
>             if (httpContext.Error != null || x == null)
>             {
>                 return null;
>             }

>             var controllerName = x.ToString();

>             var controller =
>                 (ControllerBase)
>                 ControllerBuilder.Current.GetControllerFactory()
>                     .CreateController(httpContext.Request.RequestContext, controllerName);

>             var controllerContext = new ControllerContext(httpContext.Request.RequestContext, controller);

>             var view = ViewEngines.Engines.FindPartialView(controllerContext, partialView.ViewName).View;

>             var sb = new StringBuilder();

>             using (var sw = new StringWriter(sb))
>             {
>                 using (var tw = new HtmlTextWriter(sw))
>                 {
>                     view.Render(
>                         new ViewContext(controllerContext, view, partialView.ViewData, partialView.TempData, tw), tw);
>                 }
>             }

>             return sb.ToString();
>         }
>     }