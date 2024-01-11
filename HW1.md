```
import { Application } from "https://deno.land/x/oak/mod.ts";

const app = new Application();

app.use(async (ctx) => {
  console.log(`path=${ctx.request.url.pathname}`);
  
  let bodyContent = `
    <html>
        <body>
        </body>
    </html>`;

  if (ctx.request.url.pathname === "/nqu") {
    bodyContent = `
      <html>
          <body>
              <a href="https://www.nqu.edu.tw/">NQU</a>
          </body>
      </html>`;
  } else if (ctx.request.url.pathname === "/nqu/csie") {
    bodyContent = `
      <html>
          <body>
              <a href="https://csie.nqu.edu.tw/">NQU_CSIE</a>
          </body>
      </html>`;
  } else if (ctx.request.url.pathname === "/to/nqu") {
    ctx.response.redirect('https://www.nqu.edu.tw/');
    return; // Don't set body after redirect
  } else if (ctx.request.url.pathname === "/to/nqu/csie") {
    ctx.response.redirect('https://csie.nqu.edu.tw/');
    return; // Don't set body after redirect
  }

  ctx.response.body = bodyContent;
});

console.log('Server is running at: http://127.0.0.1:8000');
await app.listen({ port: 8000 });
```