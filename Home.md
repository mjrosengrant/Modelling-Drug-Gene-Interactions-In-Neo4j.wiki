<h1>Welcome to the Modelling-Drug-Gene-Interactions-In-Neo4j wiki!</h1>

<h2>Introduction</h2>
The code provided was used to create a Neo4j graph instance of Tgen's drug target rulebase combined with the Pathway Commons gene interaction dataset. There are 4 versions of the graph which can be used for research purposes.
<ul>
<li> (Graph 1) Drug Target Rulebase Complete </li>
<li> (Graph 2) Drug Target Rulebase Only Drug-Gene Interactions </li>
<li> (Graph 3) Pathway Commons Complete (appends to Graph 1)</li>
<li> (Graph 4) Pathway Commons Only Drug-Genes (appends to Graph 2)</li>
</ul>

Graphs 1 and 3 contain information including Gene Aberrations, and references to the original rulebase CSV.

Graphs 2 and 4 contain strictly drug and gene nodes, and is more useful when looking at gene-gene interactions.

<h2>Creating Graph 1 (DTR_Complete)</h2>
<ol>
<li> Ensure that local instance of Neo4j is running</li>
<li> Open drug_rulebase_import.py </li>
<li> In the main function, ensure that the data variable points to a CSV copy of the drug rulebase</li>
<li> Make sure that all functions at bottom of main are uncommented (createDrugs, createGenes, createAberrations, createRuleNodes)</li>
<li>Execute Script</li>
</ol>

<h2>Creating Graph 2 (DTR_DrugGenes)</h2>
<ol>
<li> Ensure that local instance of Neo4j is running</li>
<li> Open drug_rulebase_import.py </li>
<li> In the main function, ensure that the data variable points to a CSV copy of the drug rulebase</li>
<li> In the main function, comment out createAberrations and createRuleNodes (leave createDrugs and createGenes)</li>
<li>Execute Script</li>
</ol>

<h2>Creating Graph 3 (pc2_complete)</h2>
<ol>
<li> Run an instance of Graph 1 in your local Neo4j</li>
<li>Download PC.Reactome.EXTENDED_BINARY_SIF.hgnc from the Pathway Commons Data website (http://www.pathwaycommons.org/pc2/downloads)</li>
<li> Open pathway_commons_import.py </li>
<li> In the main function, ensure that the variable <i>data</i> points to your copy of the Pathway Commons dataset</li>
<li>Execute Script</li>
</ol>

<h2>Creating Graph 4 (pc2_druggenes)</h2>
<ol>
<li> Run an instance of Graph 2 in your local Neo4j</li>
<li>Download PC.Reactome.EXTENDED_BINARY_SIF.hgnc from the Pathway Commons Data website (http://www.pathwaycommons.org/pc2/downloads)</li>
<li> Open pathway_commons_import.py </li>
<li> In the main function, ensure that the variable <i>data</i> points to your copy of the Pathway Commons dataset</li>
<li>Execute Script</li>
</ol>




