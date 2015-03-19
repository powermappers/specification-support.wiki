# OpenRefine Reconciliation API

[Documentation](https://github.com/OpenRefine/OpenRefine/wiki/Reconciliation-Service-API)

The OpenRefine Reconciliation API does not specify the implementation of the matching algorithm. Looking at the reconciliation APIs listed [on the wiki](https://github.com/OpenRefine/OpenRefine/wiki/Reconcilable-Data-Sources) and [in the documentation](https://github.com/OpenRefine/OpenRefine/wiki/Reconciliation-Service-API), the following match using `query` only and not `properties`:

* [Nomenklatura](https://github.com/pudo/nomenklatura/blob/master/nomenklatura/views/reconcile.py)
* [FundRef](http://labs.crossref.org/fundref-reconciliation-service/)
* [JournalTOCs (Table of Contents)](https://github.com/lawlesst/journaltocs-reconcile/blob/master/reconcile.py)
* [VIAF (Virtual International Authority File)](http://iphylo.blogspot.ca/2013/04/reconciling-author-names-using-open.html) ([source code](https://github.com/codeforkjeff/refine_viaf/tree/master/refine_viaf))
* [FAST (Faceted Application of Subject Terminology)](https://github.com/lawlesst/fast-reconcile/blob/master/reconcile.py)
* [Ordnance Survey](http://data.ordnancesurvey.co.uk/docs/reconciliation)
* [redmine-reconcile](https://github.com/dergachev/redmine-reconcile/blob/master/redmine-reconcile.py)
* [reconcile-demo](https://github.com/mikejs/reconcile-demo/blob/master/reconcile.py)
* [reconciliation_service_skeleton](https://github.com/mblwhoi/reconciliation_service_skeleton/blob/master/reconciliation_service.py)
* [phyloinformatics (except GBIF)](http://iphylo.blogspot.ca/2012/02/using-google-refine-and-taxonomic.html) ([source code](https://github.com/rdmpage/phyloinformatics/tree/master/services))

The following use `properties` to filter results in a binary fashion: that is, only results that exactly match the `properties` are then matched on the `query`.

* [Sunlight Labs: Influence Explorer](https://github.com/sunlightlabs/datacommons/blob/master/dcapi/reconcile/handlers.py)
* [Grano](https://github.com/granoproject/grano/blob/master/grano/logic/reconcile.py)
* [Grano](https://github.com/granoproject/grano/blob/master/grano/views/reconcile_api.py)
* [Open Knowledge: Helmut](https://github.com/okfn/helmut/blob/master/helmut/reconcile.py)
* [Open Knowledge: Helmut](https://github.com/okfn/helmut/blob/master/helmut/entity.py)
* [phyloinformatics (only GBIF)](https://github.com/rdmpage/phyloinformatics/blob/master/services/reconciliation_gbif_dataset.php)

[OpenCorporates](http://api.opencorporates.com/documentation/Google-Refine-Reconciliation-API) changes the scoring algorithm based on the `jurisdiction_code` and uses `sample_date` for scoring.

[RDF Refine](http://refine.deri.ie/sparqlReconDocs) lets you customize how you match, but SPARQL doesn't support scoring/ranking of results. Note that the listed [Library of Congress Subject Headings](http://freeyourmetadata.org/reconciliation/) uses RDF Refine.

The following have not been audited:

* [DBpedia](https://github.com/sparkica/dbpedia-extension) (Java)
* [open-reconcile](https://code.google.com/p/open-reconcile/source/browse/#svn%2Ftrunk%2Freconcile) (Java)
* [reconcile-csv](https://github.com/okfn/reconcile-csv) (Clojure)
* [VIVO](https://wiki.duraspace.org/display/VIVO/Extending+Google+Refine+for+VIVO) documentation unclear
