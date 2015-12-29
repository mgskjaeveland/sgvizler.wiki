= Sgvizler =

Sgvizler is a javascript which renders the result of SPARQL SELECT queries into charts or html elements. 

== Introduction ==

The name and tool relies on and/or is inspired by
[[http://www.w3.org/TR/rdf-sparql-query/ SPARQL],
[[http://code.google.com/apis/chart/ Google Visualization API],
[[http://www.sparql.org/query.html SPARQLer],
[[http://dbpedia.org/snorql/ Snorql] and
[[http://km.aifb.kit.edu/sites/spark/ Spark].  
All the major chart types offered by the Google Visualization API are supported by Sgvizler.  The user inputs a SPARQL query which is sent to a designated SPARQL endpoint. The endpoint must return the results back the query results in
[[http://www.w3.org/TR/rdf-sparql-XMLres/ SPARQL Query Results XML Format] or
[[http://www.w3.org/TR/rdf-sparql-json-res/ SPARQL Query Results in JSON format]. 
Sgvizler parses the results into the JSON
[[http://code.google.com/apis/chart/interactive/docs/datatables_dataviews.html#javascriptliteral format that Google prefers] 
and displays the chart using the Google Visualization API or a custom-made visualization or formatting function.

If you use Sgvizler in your academic work, please cite the following paper: (There is also a [[paper/eswc2012poster.pdf poster]] available.)

    ''Martin G. Skjæveland. [[http://2012.eswc-conferences.org/sites/default/files/eswc2012_submission_303.pdf Sgvizler: A JavaScript Wrapper for Easy Visualization of SPARQL Result Sets]. In: 9th Extended Semantic Web Conference (ESWC 2012), workshop and demo proceedings. Heraklion, Crete, Greece, 2012.''

== Usage ==

Include charts your web pages simply by adding html element of the following form to your page:
{{{
#!text/html
<div id="example"
     data-sgvizler-endpoint="http://sws.ifi.uio.no/sparql/npd"
     data-sgvizler-query="SELECT ?class (count(?instance) AS ?noOfInstances)
			  WHERE{ ?instance a ?class }
			  GROUP BY ?class
			  ORDER BY ?class"
     data-sgvizler-chart="google.visualization.PieChart"
     style="width:800px; height:400px;"></div>
}}}

It is simple to get started! 
Take a look at the examples and their source code. They contain everything you need to setup Sgvizler on your own
site. For more information see the Setup and UsingSgvizler wiki pages matching the selected version of Sgvizler.

See [[TroubleShooting]] should you get into trouble.

== Screenshots ==

Samples of many of the chart types and renderings that Sgvizler can produce.
Click image to see a description, live example and larger image.

[[./image/screenshot/thumb/gAreaChart.png.thumb.jpg, alt=Google.Visualization.AreaChart]] 
[[./image/screenshot/thumb/gBarChart.png.thumb.jpg, alt=Google.Visualization.BarChart]] 
[[./image/screenshot/thumb/gBubbleChart.png.thumb.jpg, alt=Google.Visualization.BubbleChart]] 
[[./image/screenshot/thumb/gGauge.png.thumb.jpg, alt=Google.Visualization.Gauge]] 
[[./image/screenshot/thumb/gGeoChart.png.thumb.jpg, alt=Google.Visualization.GeoChart]] 
[[./image/screenshot/thumb/gGeoMap.png.thumb.jpg, alt=Google.Visualization.GeoMap]] 
[[./image/screenshot/thumb/gLineChart.png.thumb.jpg, alt=Google.Visualization.LineChart]] 
[[./image/screenshot/thumb/gMotionChart.png.thumb.jpg, alt=Google.Visualization.MotionChart]] 
[[./image/screenshot/thumb/gOrgChart.png.thumb.jpg, alt=Google.Visualization.OrgChart]] 
[[./image/screenshot/thumb/gPieChart.png.thumb.jpg, alt=Google.Visualization.PieChart]] 
[[./image/screenshot/thumb/gScatterChart.png.thumb.jpg, alt=Google.Visualization.ScatterChart]] 
[[./image/screenshot/thumb/gSparkline.png.thumb.jpg, alt=Google.Visualization.ImageSparkLine]] 
[[./image/screenshot/thumb/gSteppedAreaChart.png.thumb.jpg, alt=Google.Visualization.SteppedAreaChart]] 
[[./image/screenshot/thumb/gTable.png.thumb.jpg, alt=Google.Visualization.Table]] 
[[./image/screenshot/thumb/gTimeline.png.thumb.jpg, alt=Google.Visualization.AnnotatedTimeLine]] 
[[./image/screenshot/thumb/gTreeMap.png.thumb.jpg, alt=Google.Visualization.TreeMap]] 
[[./image/screenshot/thumb/sDefList.png.thumb.jpg, alt=Sgvizler.Visualization.DefList]] 
[[./image/screenshot/thumb/sList.png.thumb.jpg, alt=Sgvizler.Visualization.List]] 
[[./image/screenshot/thumb/sMap.png.thumb.jpg, alt=Sgvizler.Visualization.Map]] 
[[./image/screenshot/thumb/sText.png.thumb.jpg, alt=Sgvizler.Visualization.Text]]
[[./image/screenshot/thumb/dForceGraph.png.thumb.jpg, alt=Sgvizler.Visualization.D3ForceGraph]] 
[[./image/screenshot/thumb/rdGraph.png.thumb.jpg, alt=Sgvizler.Visualization.DraculaGraph]] 
[[./image/screenshot/thumb/sMapWKT.png.thumb.jpg, alt=Sgvizler.Visualization.MapWKT]]


