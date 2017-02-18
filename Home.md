# Introduction
## What is Britecharts?
[Britecharts][3] is a client-side **reusable Charting Library** based on [D3.js v4][4] that allows easy and intuitive use of charts and components that can be composed together creating amazing visualizations.

## What is Britecharts for?
The idea behind Britecharts is twofold: on one side, we want to allow developers and designers with little experience on D3.js to **use great interactive charts with little initial effort**. On the other side, we want to propose a **framework for helping D3.js developers to create new D3.js charts** by following standards like [the Reusable API][1] and [Test Driven Development][2].

## What problem does Britecharts Solve?
The project is just an implementation of the Reusable API, and as such, it solves the problems of regular D3.js charts, namely: lack of modularity, high complexity, low re-usability and null test-ability. 

We also wanted to accomplish this with some aesthetic taste, so almost anybody could have a beautiful chart working out of the box.

## What philosophy does Britecharts follow?
We wanted to allow developers to work in D3.js code with a long term mindset, not just by creating 1-of charts, but by building high-quality tested components that can be composed to create great data visualizations.

In order to accomplish this, it was key to create an environment where your charts could be tested, the same way we test other parts of our day to day complex systems.

We also wanted to transform the developer environment in a healthy playground, using the chart demos as our sandbox to try new features and improvements.

# Installing
We have written a small [Getting Started Guide][5] to help you setting up Britecharts on your project.

# Using it
A Britechart has an API based on the setting of different properties on a chart instance before applying it to its container and data. It looks more or less like this:

```
var container = d3Selection.select('.chart-container'),
        lineChart = new LineChart();

    if (container.node()) {
        lineChart
            .tooltipThreshold(tooltipShouldShowThreshold)
            .margin(chartMargin)
            .height(chartHeight)
            .width(chartWidth);
    }
    // This line gets together container, data and chart
    container.datum(data).call(lineChart);
```

Every chart has a series of properties that are public, and you can find them on each chart's API menu on the [docs homepage][3]. Here is an example for the [Bar Chart][6]. 

The properties that are public are not the only ones that could be configurable, so we have tried to make those options grow with our requirements while the project was private. Now, we want to do it basing it on our user's needs, so don't hesitate to check our [issues page][7] and ask for the configuration objects that you are missing.

### Data Formats
In the [Global][9] section of the docs you can see what the data format required for each chart is. 

# Development
If you are excited about Britecharts, want to add more configurable properties or even create your own chart, please check our [Contributing Guide][8]. In it we will walk you over the development environment setup, run our docs and demos and create new Pull Requests.


[1]:https://www.eventbrite.com/engineering/leveling-up-d3-the-reusable-chart-api/
[2]:https://www.eventbrite.com/engineering/leveling-up-d3-test-driven-development/
[3]:http://eventbrite.github.io/britecharts/
[4]:https://www.d3js.org
[5]:http://eventbrite.github.io/britecharts/tutorial--_GETTINGSTARTED.html
[6]:http://eventbrite.github.io/britecharts/module-Bar.html
[7]:https://github.com/eventbrite/britecharts/issues
[8]:http://eventbrite.github.io/britecharts/tutorial--_CONTRIBUTING.html
[9]:http://eventbrite.github.io/britecharts/global.html





[1]: http://d3js.org/

