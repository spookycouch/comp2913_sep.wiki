<h1>Introduction: libraries, structure</h1>
<ul>
<li>Templating: EJS to render variables and dynamic elements</li>
<li>Routing: Express.JS as routing engine for both REST API and Website Engine</li>
<li>Modules: NodeJS scaffolding technique as structure</li>
</ul>
<h2>1. EJS</h2>
In order to render a dynamic webpage, we first focus on the way we are going to handle the application layer:
<h3>


app.get("/", function (req, res) {

    let data = module.getData();

    // Render
    res.render(path.join(__dirname + '/views/index.ejs'),
    {
        data: data,
    });
});
</h3>
