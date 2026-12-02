# Changelog

All notable changes to this ontology. Versions follow `owl:versionInfo` in every
module; the namespace `https://w3id.org/archimate#` stays the same.

## 0.5.1-concept (2026-12-02)

Version metadata, as agreed in the ArchiMate RDF community
(archimate-rdf-community/discussions#8):

* Every module now has an `owl:versionIRI` with the release number in front of
  the module path, for example `https://w3id.org/archimate/0.5.1` for the core
  and `https://w3id.org/archimate/0.5.1/matrix` for the matrix.
* `owl:priorVersion` and `owl:backwardCompatibleWith` point at the same module
  in 0.5.0.
* Releases are git tags from now on: `v0.5.0` (tagged afterwards on the 0.5.0
  commit) and `v0.5.1`. A w3id rule makes the version IRIs resolve to the
  tagged files.
* The README states the versioning rule: term IRIs stay the same, and a major
  version is any change after which valid data no longer validates.

No term changed. Validation results on the example models are the same as in
0.5.0.

## 0.5.0-concept (2026-12-01)

Added, in the core (`archimate.ttl`), the generic metamodel concepts that the
shared concept inventory of the ArchiMate RDF community lists and that this
ontology did not declare yet (archimate-rdf-community/discussions#10):

* `am:Aspect`: the classification of element types by aspect. The five aspect
  classes (`am:ActiveStructureElement`, `am:BehaviorElement`,
  `am:PassiveStructureElement`, `am:MotivationElement`, `am:CompositeElement`)
  are now also instances of `am:Aspect` (punning).
* `am:InternalActiveStructureElement` and `am:ExternalActiveStructureElement`,
  with the actors, roles, collaborations, components, nodes, devices, system
  software, equipment and facilities as internal, and the interfaces as
  external.
* `am:InternalBehaviorElement` and `am:ExternalBehaviorElement`, with
  `am:Process` and `am:Function` as internal and `am:Service` as external.
* `am:CollectiveBehaviorElement`: interaction in 3.2. The three deprecated
  interactions in the 3.2 profile are now also subclasses of it.
* `am:Property`, `am:property`, `am:propertyKey`, `am:propertyValue`: a property
  with a name and a value on a concept, view or model (the `properties` of the
  Model Exchange Format).

No existing IRI changed. Validation results on the example models are the same
as in 0.4.0.

## 0.4.0-concept (2026-11-15)

Added, in the views module (`archimate-views.ttl`, `https://w3id.org/archimate/views`):

* `am:Model`: an ArchiMate model, the whole of concepts, views, and folders
  that is managed and exchanged as one (the `model` element of the Model
  Exchange File Format).
* `am:Folder`: a folder in the organization of a model (an `item` in the
  `organizations` of the exchange format). A folder says nothing about the
  meaning of its contents.
* `am:inModel`: the model that a concept, view, or folder belongs to.
* `am:inFolder`: the folder that contains a concept, view, or other folder.

Why: a source graph that holds a model without loss (SemanticXL keeps its
models in a triplestore, one graph per model, one node per element,
relationship, view, and folder) needs to say which model a node belongs to,
and needs folders that can be empty. Like views, these terms describe how a
model is organized, not what its concepts mean, so they live in the views
module and not in the core. No existing IRI changed.

Also:

* SKOS definitions (Dutch and English) for the two new classes in
  `archimate-skos.ttl`, from `scripts/generate_skos_ttl.py`.
* `archimate-alignments.ttl` regenerated: `am:Model skos:exactMatch` the
  `Model` class of the ArchiMate 3.2 ontology by Alberto D. Mendoza.
* All modules at `0.4.0-concept`.

## 0.3.0-concept (2026-11-03)

* Own namespace `https://w3id.org/archimate#` (was `https://purl.org/archimate#`),
  registered in perma-id/w3id.org#7063.
* Alignments to the ArchiMate 3.2 ontology by Alberto D. Mendoza and to
  bp4mc2 archimate2rdf; the flattened matrix and its shapes.
