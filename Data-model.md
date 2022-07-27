(very raw draft)


BrowsePath - base class for guided-drilldown-browsing without specifying a search term
  - id
  - name
  - description

BrowsePathStep - class describing a single step in the guided-drilldown-browsing
  - step_id
  - parent_step_id (for nesting)
  - path_id
  - source_id
  - title
  - content_strategy (e.g. "show BrowsePathSteps with parent_step_id = this step_id", "show all children of [URL] category on Wikipedia", "show all items that are instance-of [URL] on Wikidata")
  - URL
  - additional_content_params (additional params per content_strategy)

Source - base class for queryable sources (e.g. Wikipedia, NLI)
  - id
  - name
  - home URL
  - query_engine (specify one of the known query algorithms the system was programmed for)
  - query_template (in some sites, allowing config to specify a query template in which the query terms are inserted would make sense, e.g. different language Wikipedias)

Research - base class for research projects
  - id
  - user_id
  - applied_filters (blob saving current state of applied filters over sources and facets)
  - status (open, abandoned [auto-set after N days of no activity], finished [declared by user])

Topic - base class for research topics
  - title
  - summary
  (the sub-classes below would have custom fields, ideally mapped to Wikidata:)

   Person < Topic
    - birthdate
    - deathdate
    - birthdatestr
    - deathdatestr
    - gender
    - birthplacestr
    - deathplacestr
    - birthplace_qid
    - deathplace_qid

  Place < Topic
    (TBD)
  Event < Topic
    (TBD)
  Group < Topic
    (TBD)
  Concept < Topic
    (TBD)
  TimeRange < Topic
    (TBD)

Record - base class for additional found records for topic
  - id
  - research_id
  - source id
  - record id in source
  - record_type (primary, secondary) - primary = main record for topic in source (e.g. the Wikidata Item for a Person, the NLI ID)
  - title
  - summary
  - date
  - record type
  - status (new, rejected, selected, flagged[maybe])

Asset - base class for media assets associated with records
  - id
  - record_id (foreign key of Record)
  - title (if available)
  - description (if available)
  - mime_type (e.g. image/jpeg, video/mp4)
  - metadata (general buffer for whatever metadata is available)
  - thumbnail_url
  - fullres_url

Statistics - document stats for a single source for a single completed research
  - research_id
  - source_id
  - total_results
  - selected_results
  - selected_percentage

TODO: model current-research saved items
