<div align="center">
  <a href="https://github.com/SRIJANM-149"><img width="160" src="https://avatars.githubusercontent.com/u/253926700?v=4" alt="Srijan Mishra"></a>
  <h1>Learning R</h1>
  <p>Author: <a href="https://github.com/SRIJANM-149">Srijan Mishra</a></p>
</div>

R is a language for statistics, data analysis and graphics. This page is my reading list for it: free books, tutorials, blogs and video lectures, sorted by topic. Links were checked in December 2026. Ones that had died were removed or pointed to their new home.

If you only want to know where to start, read the [study path](#study-path) first.

## Contents

- [Study path](#study-path)
- [Topics](#topics)
  - [Getting started](#getting-started)
  - [Functions](#functions)
  - [Wrangling](#wrangling)
  - [Joining data](#joining-data)
  - [Visualization](#visualization)
  - [Statistics](#statistics)
  - [Spatial data](#spatial-data)
  - [Shiny](#shiny)
  - [Web scraping](#web-scraping)
  - [Generative art](#generative-art)
  - [Other references](#other-references)
- [Books](#books)
- [Blogs](#blogs)
- [Practice](#practice)
- [Podcasts](#podcasts)
- [Video lectures](#video-lectures)
- [Is this list enough?](#is-this-list-enough)

## Study path

The list below is long, and most of it is reference material. This is the order I'd actually work through it in.

1. Install R and an editor (RStudio or Positron). Read the first few chapters of [Hands-On Programming with R](https://rstudio-education.github.io/hopr/) to learn objects, vectors and functions.
2. Work through [R for Data Science (2e)](https://r4ds.hadley.nz/) from start to finish and do the exercises. This covers importing, cleaning, transforming and plotting data.
3. Pick up statistics alongside it with [Statistical Inference via Data Science](https://moderndive.com/) or [Learning Statistics with R](https://learningstatisticswithr.com/).
4. Do small projects. [TidyTuesday](https://github.com/rfordatascience/tidytuesday) gives you a new dataset every week.
5. Once you write R regularly, read [Advanced R](https://adv-r.hadley.nz/) to understand how the language works underneath.
6. Branch out by need: [Tidy Modeling with R](https://www.tmwr.org/) for models, [Mastering Shiny](https://mastering-shiny.org/) for web apps, [R Packages](https://r-pkgs.org/) for sharing your code.

Keep the [Posit cheatsheets](https://posit.co/resources/cheatsheets/) open while you work.

## Topics

### Getting started

- [Hands-On Programming with R](https://rstudio-education.github.io/hopr/) - Teaches R through three small projects (dice, cards, a slot machine). Good if you have never programmed. Garrett Grolemund.
- [Intro to R, part 1](https://colab.research.google.com/drive/1dLsdGbkvgn1JbWgsy9Z-pFmPd_2MG4Xu?usp=sharing) - Colab notebook on operators, objects, functions and data frames, with exercises. Fabio Votta.
- [Intro to R, part 2](https://colab.research.google.com/drive/14CRElnKewnp5MnlxhqVu6OOcIXd-Bkaj?usp=sharing) - Follow-up notebook on cleaning data with janitor, tidyr and dplyr. Fabio Votta.
- [Introduction to Data Analysis with R](https://jmbuhr.de/dataIntro20/) - Lecture series with videos, scripts and exercises on R, the tidyverse and basic statistics. Jannik Buhr.
- [R Coder](https://r-coder.com) - Tutorials split into data structures, wrangling, programming, import/export and graphics.
- [DataFlair R tutorials](https://data-flair.training/blogs/r-tutorials-home/) - Tutorials sorted into beginner, intermediate and expert.
- [Tutorials Point](https://www.tutorialspoint.com/r/index.htm) - Short reference pages covering the basics, data interfaces, charts and some statistics.

### Functions

- [Functions, R for Data Science](https://r4ds.hadley.nz/functions.html) - When and how to write your own functions.
- [Functions, Advanced R](https://adv-r.hadley.nz/functions.html) - How functions work in R: arguments, lazy evaluation, environments. Read this after you've written a few. Hadley Wickham.

### Wrangling

- [Data Wrangling part 1: selecting columns](https://suzanbaert.netlify.app/2018/01/dplyr-tutorial-1/) - Suzan Baert.
- [Data Wrangling part 2: transforming columns](https://suzanbaert.netlify.app/2018/02/dplyr-tutorial-2/) - Suzan Baert.
- [Data Wrangling part 3: filtering rows](https://suzanbaert.netlify.app/2018/02/dplyr-tutorial-3/) - Suzan Baert.
- [Data Wrangling part 4: summarizing and slicing](https://suzanbaert.netlify.app/2018/04/dplyr-tutorial-4/) - Suzan Baert.
- [data.table: a gentle introduction](https://atrebas.github.io/post/2020-06-17-datatable-introduction/) - The basic data.table syntax for everyday wrangling. Atrebas.
- [data.table and dplyr tour](https://atrebas.github.io/post/2019-03-03-datatable-dplyr/) - The same tasks written in both packages, side by side. Atrebas.
- [The ultimate R data.table cheat sheet](https://www.infoworld.com/article/3575086/the-ultimate-r-datatable-cheat-sheet.html) - Searchable table of data.table and tidyverse code for common tasks. Sharon Machlis.
- [Syntax equivalents: base R vs tidyverse](https://tavareshugo.github.io/data_carpentry_extras/base-r_tidyverse_equivalents/base-r_tidyverse_equivalents.html) - Useful when you read older code written in base R. Hugo Tavares.
- [From base R to stringr](https://stringr.tidyverse.org/articles/from-base.html) - String functions in base R mapped to their stringr versions. Sara Stoudt.

### Joining data

- [Joining Data in R with dplyr](https://rpubs.com/williamsurles/293454) - Course notes on mutating joins, filtering joins and set operations. William Surles.

### Visualization

- [A ggplot2 tutorial for beautiful plotting in R](https://cedricscherer.netlify.app/2019/08/05/a-ggplot2-tutorial-for-beautiful-plotting-in-r/) - One long post that goes through axes, legends, themes, facets, colors and many chart types. Cédric Scherer.
- [Graphics in R with ggplot2](https://www.statsandr.com/blog/graphics-in-r-with-ggplot2/) - Antoine Soetewey.
- [R Graphics Cookbook](https://r-graphics.org/) - Problem-and-solution recipes for ggplot2. Winston Chang.
- [Top 50 ggplot2 visualizations](http://r-statistics.co/Top50-Ggplot2-Visualizations-MasterList-R-Code.html) - Charts grouped by what you want to show, each with code. Selva Prabhakaran.
- [The R Graph Gallery](https://www.r-graph-gallery.com/) - Hundreds of charts with the code that made them. Yan Holtz.
- [From Data to Viz](https://www.data-to-viz.com/) - Decision tree that suggests a chart type for your data. Yan Holtz.
- [ggplot2 theme reference](https://ggplot2.tidyverse.org/reference/theme.html) - Every theme element you can change.
- [ggplot2 extensions gallery](https://exts.ggplot2.tidyverse.org/gallery/) - Packages that add geoms, themes and layouts to ggplot2.
- [Awesome ggplot2](https://github.com/erikgahner/awesome-ggplot2) - A longer list of ggplot2 tutorials and packages. Erik Gahner Larsen.
- [Combine multiple ggplots into a figure](https://www.datanovia.com/en/lessons/combine-multiple-ggplots-into-a-figure/) - Alboukadel Kassambara.
- [Time-based heatmaps in R](https://www.littlemissdata.com/blog/heatmaps) - Laura Ellis.
- [htmlwidgets for R](https://www.htmlwidgets.org/) - Gallery of interactive JavaScript charts you can drive from R.
- [r-color-palettes](https://github.com/EmilHvitfeldt/r-color-palettes) - Most color palettes available in R packages, in one place. Emil Hvitfeldt.
- [Coolors](https://coolors.co/) - Palette generator with a contrast checker.
- [Color Hex](https://www.color-hex.com/) - Look up hex color codes.
- [Chart suggestions](https://extremepresentation.typepad.com/files/choosing-a-good-chart-09.pdf) - One-page PDF for picking a chart type. Andrew Abela.
- [The Data Visualization Catalogue](https://datavizcatalogue.com/index.html) - What each chart type is for. Severino Ribecca.
- [The Graphic Continuum](https://www.informationisbeautifulawards.com/showcase/611-the-graphic-continuum) - Poster of chart types grouped by purpose. Jonathan Schwabish and Severino Ribecca.

### Statistics

- [Descriptive statistics](https://rcompanion.org/handbook/C_02.html) - Salvatore S. Mangiafico.
- [Descriptive statistics in R](https://statsandr.com/blog/descriptive-statistics-in-r/) - How to compute the usual summaries and plot them. Antoine Soetewey.
- [Plotting distributions (ggplot2)](http://www.cookbook-r.com/Graphs/Plotting_distributions_(ggplot2)/) - Histograms, density curves and box plots. Winston Chang.
- [Gallery of statistical distributions](https://www.itl.nist.gov/div898/handbook/eda/section3/eda366.htm) - Shapes and formulas for common distributions. NIST/SEMATECH.
- [Essential math for data science](https://medium.com/s/story/essential-math-for-data-science-why-and-how-e88271367fbd) - Which math topics matter for data work, and why. Tirthajyoti Sarkar.

### Spatial data

- [An introduction to choropleth maps in R](https://rstudio-pubs-static.s3.amazonaws.com/324400_69a673183ba449e9af4011b1eeb456b9.html) - Henry Cann.
- [Map plots created with R and ggmap](https://www.littlemissdata.com/blog/maps) - Laura Ellis.
- [Plot spatial data and shapefiles in R](https://www.youtube.com/watch?v=uZtto0cYjZM) - Video from the "math et al" channel.
- See also [Geocomputation with R](https://geocompr.robinlovelace.net/) under Books.

### Shiny

- [Shiny: get started](https://shiny.posit.co/r/getstarted/) - The official introduction. Posit.
- [Shiny articles](https://shiny.posit.co/r/articles/) - Official articles on individual topics, mostly past the beginner stage. Posit.
- [Building Shiny apps: an interactive tutorial](https://deanattali.com/blog/building-shiny-apps-tutorial/) - Hands-on companion to his [slides](https://docs.google.com/presentation/d/1dXhqqsD7dPOOdcC5Y7RW--dEU7UfU52qlb0YD3kKeLw/edit). Dean Attali.
- [Awesome R Shiny](https://github.com/grabear/awesome-rshiny) - List of Shiny packages and resources. Rob Gilmore.
- See also [Mastering Shiny](https://mastering-shiny.org/) and [Engineering Production-Grade Shiny Apps](https://engineering-shiny.org/) under Books.

### Web scraping

- [R web scraping cheat sheet](https://github.com/yusuzech/r-web-scraping-cheat-sheet) - Reference for rvest, httr and RSelenium. Yifu Yan and others.

### Generative art

- [William Chase](https://www.williamrchase.com/) - Art made entirely in R, with write-ups on how each series was built.

### Other references

- [Help me help you: creating reproducible examples](https://www.youtube.com/watch?v=5gqksthQ0cM) - How to write a small, runnable example when you ask for help or report a bug, using the [reprex](https://reprex.tidyverse.org) package. Jenny Bryan.
- [fakir](https://thinkr-open.github.io/fakir/) - Generates fake datasets for tutorials and testing. Colin Fay.

## Books

All of these can be read online for free unless marked (paid).

Beginner

- [Hands-On Programming with R](https://rstudio-education.github.io/hopr/) - Garrett Grolemund.
- [R for Data Science (2e)](https://r4ds.hadley.nz/) - Import, tidy, transform, visualize and model data. The [first edition](https://r4ds.had.co.nz/) has [community exercise solutions](https://jrnold.github.io/r4ds-exercise-solutions/). Hadley Wickham, Mine Çetinkaya-Rundel and Garrett Grolemund.
- [A Sufficient Introduction to R](https://dereksonderegger.github.io/570L/) - Written for people who have never programmed. Derek L. Sonderegger.
- [An Introduction to R](https://intro2r.com/) - Alex Douglas, Deon Roos, Francesca Mancini, Ana Couto and David Lusseau.
- [An Introduction to R (R Core)](https://cran.r-project.org/doc/manuals/r-release/R-intro.pdf) - The official manual. Dry, but accurate. Bill Venables, David M. Smith and the R Core Team.
- [R Programming for Data Science](https://leanpub.com/rprogramming) - Material from the Johns Hopkins Data Science Specialization. Pay what you want. Roger D. Peng.
- [Modern R with the tidyverse](https://b-rodrigues.github.io/modern_R/) - Fast route for people who already know another language. Bruno Rodrigues.
- [R Cookbook (2e)](https://rc2e.com/index.html) - Short recipes for specific problems. James (JD) Long and Paul Teetor.
- [Introduction to R and spatial data with raster and terra](https://rspatial.org/intr/index.html) - A short general introduction to the language. Robert Hijmans.

Statistics and modelling

- [Statistical Inference via Data Science](https://moderndive.com/) - Introductory statistics taught through R and the tidyverse. Chester Ismay and Albert Y. Kim.
- [Learning Statistics with R](https://learningstatisticswithr.com/) - Undergraduate psychology statistics course in R. Danielle Navarro.
- [Answering Questions with Data](https://crumplab.github.io/statistics/) - Introductory statistics written for readers who are uneasy with maths. Matthew J. C. Crump.
- [Introduction to Probability and Statistics Using R](http://www.atmos.albany.edu/facstaff/timm/ATM315spring14/R/IPSUR.pdf) - Descriptive statistics, then probability, then inference. G. Jay Kerns.
- [Modern Statistics with R](http://www.modernstatisticswithr.com/) - Wrangling through to predictive modelling, with over 200 worked exercises. Måns Thulin.
- [Practical Regression and Anova using R](https://cran.r-project.org/doc/contrib/Faraway-PRA.pdf) - When to use which regression method. Julian Faraway.
- [An Introduction to Statistical Learning](https://www.statlearning.com/) - The standard first text on machine learning methods, with R labs. Gareth James, Daniela Witten, Trevor Hastie and Robert Tibshirani.
- [Tidy Modeling with R](https://www.tmwr.org/) - Building models with the tidymodels packages. Max Kuhn and Julia Silge.
- [Forecasting: Principles and Practice](https://otexts.com/fpp3/) - Time series forecasting. Rob J Hyndman and George Athanasopoulos.
- [Exploratory Data Analysis with R](https://bookdown.org/rdpeng/exdata/) - Summarizing and plotting data before modelling it. Roger D. Peng.

Data science courses in book form

- [Introduction to Data Science](https://rafalab.github.io/dsbook/) - Class notes from the HarvardX Data Science series: probability, inference, regression, machine learning, plus Git, the shell and R Markdown. Rafael A. Irizarry.
- [Data Science in a Box](https://datasciencebox.org/index.html) - A full introductory course with slides and labs. Mine Çetinkaya-Rundel.
- [Data Science in Education Using R](https://datascienceineducation.com/) - Ryan A. Estrellado, Emily A. Bovee, Jesse Mostipak, Joshua M. Rosenberg and Isabella C. Velásquez.
- [Practical Data Science with R](https://www.manning.com/books/practical-data-science-with-r-second-edition) - The whole process of a data project, from planning to deployment (paid). Nina Zumel and John Mount.
- [Practicals and exercises](http://www.columbia.edu/~cjd11/charles_dimaggio/DIRE/resources/R/practicalsBookNoAns.pdf) - Exercise set for working with data in R. Charles DiMaggio.

Graphics

- [ggplot2: Elegant Graphics for Data Analysis](https://ggplot2-book.org/index.html) - The grammar behind ggplot2, with plenty of code. Hadley Wickham.
- [R Graphics Cookbook](https://r-graphics.org/) - Winston Chang.

Text, spatial and specialist topics

- [Text Mining with R](https://www.tidytextmining.com/) - Julia Silge and David Robinson.
- [Supervised Machine Learning for Text Analysis in R](https://smltar.com/) - Emil Hvitfeldt and Julia Silge.
- [Geocomputation with R](https://geocompr.robinlovelace.net/) - Reading, mapping and modelling geographic data. Robin Lovelace, Jakub Nowosad and Jannes Muenchow.
- [JavaScript for R](https://book.javascript-for-r.com/) - Using JavaScript inside R projects. John Coene.

Programming in depth

- [Advanced R](https://adv-r.hadley.nz/) - How R works as a language. There are [exercise solutions](https://advanced-r-solutions.rbind.io/). Hadley Wickham.
- [Efficient R Programming](https://csgillespie.github.io/efficientR/) - Making both your code and your workflow faster. Colin Gillespie and Robin Lovelace.
- [R Packages (2e)](https://r-pkgs.org/) - Turning your code into a package. Hadley Wickham and Jennifer Bryan.
- [The R Inferno](http://www.burns-stat.com/pages/Tutor/R_inferno.pdf) - The traps and oddities of R, explained. Patrick Burns.
- [The Art of R Programming](https://nostarch.com/artofr.htm) - Software development in R (paid). Norman Matloff.
- [The Book of R](https://nostarch.com/bookofr) - Programming and statistics together, for a first course (paid). Tilman M. Davies.
- [R language manuals](https://stat.ethz.ch/R-manual/R-patched/doc/html/) - The reference manuals from the R Core Team.
- [Happy Git and GitHub for the useR](https://happygitwithr.com/) - Setting up Git with R and RStudio. Jenny Bryan and others.

Shiny

- [Mastering Shiny](https://mastering-shiny.org/) - [Exercise solutions](https://mastering-shiny-solutions.org/index.html). Hadley Wickham.
- [Engineering Production-Grade Shiny Apps](https://engineering-shiny.org/) - Taking a Shiny app to production. Colin Fay, Sébastien Rochette, Vincent Guyader and Cervan Girard.

For more, the [Big Book of R](https://www.bigbookofr.com/) indexes several hundred free R books.

## Blogs

- [R Weekly](https://rweekly.org/) - Weekly roundup of new R posts, packages and tutorials.
- [R-bloggers](https://www.r-bloggers.com/) - Aggregates posts from hundreds of R blogs.
- [Julia Silge](https://juliasilge.com/blog/) - Modelling with tidymodels and text analysis.
- [Cédric Scherer](https://cedricscherer.netlify.app/) - Data visualization with ggplot2.
- [Data Imaginist](https://www.data-imaginist.com/) - Thomas Lin Pedersen, who maintains ggplot2 and several graphics packages.
- [Rebecca Barter](http://www.rebeccabarter.com/blog/) - Clear explanations of tidyverse tools and messy real-world data.
- [Stats and R](https://www.statsandr.com/) - Statistical concepts and how to apply them in R. Antoine Soetewey.
- [Statistics Globe](https://statisticsglobe.com/) - Short answers to specific R questions. Joachim Schork.
- [Musings on R](https://martinctc.github.io/blog/) - dplyr versus data.table, Shiny, data cleaning, web scraping. Martin Chan.
- [Tony ElHabr](https://tonyelhabr.rbind.io/) - Sports analytics and energy markets.
- [Alex Cookson](https://www.alexcookson.com/) - Visualizations and walkthroughs using data about books, films and musicals.
- [HighlandR](https://johnmackintosh.net/) - Chart makeovers and techniques from work. John Mackintosh.
- [Ryo Nakagawara](https://ryo-n7.github.io/) - Reporting, packages and Shiny apps.
- [Tidy Ecology](https://tidyecology.com/) - R for ecologists: diversity indices, ordination, occupancy and population models, with downloadable scripts.

## Practice

Reading alone won't teach you R. These give you problems to solve.

- [TidyTuesday](https://github.com/rfordatascience/tidytuesday) - A new dataset every week to clean and plot. Looking at other people's code afterwards is half the value.
- [swirl](https://swirlstats.com/) - Interactive lessons that run inside the R console.
- [Exercism R track](https://exercism.org/tracks/r) - Small programming exercises with optional mentor feedback.
- [R for Data Science Online Learning Community](https://www.rfordatasci.com/) - Study groups that read R for Data Science and other books together.

## Podcasts

- [Not So Standard Deviations](http://nssdeviations.com/) - Roger Peng and Hilary Parker on data science in academia and industry.

## Video lectures

- [David Robinson](https://www.youtube.com/channel/UCeiiqmVK07qhY-wvg3IZiZQ) - Unscripted TidyTuesday analyses, start to finish. His [annotations](https://github.com/dgrtwo/data-screencasts/tree/master/screencast-annotations) index what each video covers.
- [Julia Silge](https://www.youtube.com/channel/UCTTBgWyJl2HrrhQOOc710kA) - tidymodels walkthroughs: classification, imputation, PCA, resampling, text models.
- [TidyX](https://www.youtube.com/channel/UCP8l94xtoemCH_GxByvTuFQ) - Hosts go through other people's TidyTuesday code line by line.
- [David Jablonski](https://www.youtube.com/channel/UCzE7zgPikKvVUJPBKrndHMA) - UC Berkeley R Bootcamp: basics, data handling, programming, graphics, statistics.
- [MarinStatsLectures](https://www.youtube.com/c/marinstatlectures/featured) - Descriptive statistics, ANOVA, bootstrapping, regression, probability distributions.
- [StatQuest with Josh Starmer](https://www.youtube.com/playlist?list=PLblh5JKOoLUJJpBNfk8_YadPwDTO2SCbx) - Statistics and machine learning in R: PCA, random forests, ROC/AUC, ridge and lasso.
- [R Programming 101](https://www.youtube.com/c/RProgramming101/featured) - Cleaning, manipulating and visualizing data, plus statistical tests.
- [RichardOnData](https://www.youtube.com/playlist?list=PLOKCg4WX8ZG4nboHnOgA8PJxGWnO4csiZ) - dplyr, ggplot2, lubridate, forcats, stringr and the base R functions you'll use most.
- [Statistics Globe](https://www.youtube.com/channel/UCyHEww8_SCdxZvEnkCfi55w) - Short videos on specific problems: formatting, reordering, strings, ggplot2.
- [Ben Stenhaug](https://www.youtube.com/user/benastenhaug/videos) - Reading data, purrr, t-tests, item response theory.
- [Andrew Couch](https://www.youtube.com/channel/UCnwYO3Sz_emBTC1sTZ6TlsQ) - Modelling, functions, dashboards, forecasting.
- [Colin Quirk](https://www.youtube.com/channel/UC-vtwz7ueU2dtnHk5e-WblA) - Regular expressions, data types, Shiny, gganimate.
- [Data Science with Tom](https://www.youtube.com/channel/UCb5aI-GwJm3ZxlwtCsLu78Q) - Time series, ggraph and tidytext, tidymodels.
- [Data Analysis and Visualization Using R](https://www.youtube.com/channel/UClLf9MZuUy89IwGtRHC0RzQ) - Videos for an online course of the same name.
- [Dragonfly Statistics](https://www.youtube.com/c/DragonflyStatistics/videos) - Random walks, Markov chains, feature engineering, data.table, classifiers.
- [Richard Webster](https://www.youtube.com/channel/UC5ktyacv_aPSBmKB7uX5Piw/videos) - paste, the apply family, loops, conditionals, handling NAs.
- [IDG TECHtalk: Do More with R](https://www.youtube.com/playlist?list=PL7D2RMSmRO9JOvPC1gbA8Mc3azvSfm8Vv) - Short how-tos on Shiny, data.table, APIs, Git, packages, running Python from R.
- [Simplilearn: R for beginners](https://www.youtube.com/playlist?list=PLEiEAq2VkUUKAw0aAJ1W4jpZ1q9LpX4yG) - Charts, regression, random forests, SVMs, clustering, time series.
- [StatistikinDD](https://www.youtube.com/c/StatistikinDD/featured) - Running R in parallel, visualization, regression.
- [Cédric Scherer](https://www.youtube.com/playlist?list=PLd6eTXMmV3X-4-pHkZSJwHRACzSSyeT9T) - Talks on ggplot2, Shiny and data visualization.
- [Dean Attali](https://www.youtube.com/c/DAattali/videos) - Shiny, including several videos on debugging.
- [Shiny Developer Series](https://www.youtube.com/c/ShinyDeveloperSeries/videos) - Interviews with people who build Shiny packages and apps.
- [Lander Analytics](https://www.youtube.com/channel/UC2-hKemnrmVCH_29duyJ26A/videos) - Conference talks on many topics.

## Is this list enough?

For the core of R, yes. R for Data Science, Advanced R and the statistics books above cover what most people need for data analysis, and they're free. You can't run out of material here.

What a plain list doesn't give you:

- An order. Most entries are reference material, not a course. That's why the [study path](#study-path) is at the top.
- Enough practice. Reading code is not the same as writing it. Spend at least as much time on the [Practice](#practice) section and your own projects as on reading.
- Reporting. Quarto (or the older R Markdown) is how most R work gets shared. Start with the [Quarto guide](https://quarto.org/docs/get-started/).
- Testing and debugging. Covered in [R Packages](https://r-pkgs.org/testing-basics.html) and the [debugging chapter of Advanced R](https://adv-r.hadley.nz/debugging.html), but easy to skip.
- Freshness. Some entries date from 2018 to 2020. R itself changes slowly, but packages such as Shiny and the tidyverse have changed their APIs since. When an old tutorial and the current package documentation disagree, trust the documentation.

---

<div align="center">
  <img width="48" src="https://avatars.githubusercontent.com/u/253926700?v=4" alt="Srijan Mishra"><br>
  Maintained by <a href="https://github.com/SRIJANM-149">Srijan Mishra</a> · <a href="#contents">Back to top</a>
</div>
