---
title: 'Training Resources AI-driveN Exploration Repository (ELIXIR TRAINER)'
title_short: 'ELIXIR TRAINER'
tags:
  - knowledge graphs
  - metadata
  - training
authors:
  - name: Vincent Emonet
    orcid: 0000-0002-1501-1082
    affiliation: 2
    role: Software, Data curation, Validation, Writing, Conceptualization, Funding acquisition, Supervision
  - name: Phil Reed
    affiliation: 4
    orcid: 0000-0002-4479-715X
    role: Data curation, Resources, Validation, Writing, Conceptualization, Supervision
  - name: Panayiotis Smeros
    affiliation: 1
    orcid: 0009-0004-5814-5824
    role: Software, Data curation, Visualization, Writing, Conceptualization, Supervision
  - name: Ana Osojnik
    affiliation: 3
    orcid: 0000-0001-6691-2959
    role: Software, Data curation, Validation, Writing
  - name: Jerven Bolleman
    orcid: 0000-0002-7449-1266
    affiliation: 1
    role: Data curation, Validation
  - name: Finn Bacall
    affiliation: 2
    orcid: 0000-0002-0048-3300
    role: Data curation, Resources, Validation
  - name: Geert van Geest
    affiliation: 1
    orcid: 0000-0002-1561-078X
    role: Data curation, Validation, Writing, Conceptualization, Funding acquisition, Supervision

affiliations:
  - name: SIB Swiss Institute of Bioinformatics, Switzerland
    index: 1
    ror: 002n09z45
  - name: The University of Manchester, UK
    index: 2
    ror: 027m9bs27
  - name: Leibniz Institute DSMZ-German Collection of Microorganisms and Cell Cultures GmbH
    index: 3
    ror: 02tyer376


date: 13 November 2026
cito-bibliography: paper.bib
event: biohackathon2026
biohackathon_name: "BioHackathon Europe 2026"
biohackathon_url:   "https://biohackathon-europe.org/"
biohackathon_location: "Barcelona, Spain, 2026"
group: Project 15
# URL to project git repo --- should contain the actual paper.md:
git_url: https://github.com/elixir-europe-training/ELIXIR-trainer
# This is the short authors description that is used at the
# bottom of the generated paper (typically the first two authors):
authors_short: Vincent Emonet, Phil Reed, et al.
---

\setlength{\textfloatsep}{12pt}
\setlength{\abovecaptionskip}{10pt}
\setlength{\belowcaptionskip}{8pt}

# Introduction

Training registries such as ELIXIR TeSS, Glittr.org and the SciLifeLab Training Portal describe thousands of training materials, events and contributors in the life sciences. Each registry publishes this metadata on its own website, with its own search. Questions that cross record types or registries cannot be asked there, for example "who teaches single-cell courses in Switzerland?" or "which providers organized the most online courses last year?". AI assistants have no structured access to this metadata, and answer questions on trainings from what they memorized.

The Training Resources AI-driveN Exploration Repository (TRAINER) continues the work of BioHackathon Europe 2025[@panouris_2025], and delivers the metadata of three registries in one public knowledge graph, usable by people and by AI agents:

- It **integrates** TeSS (which includes Glittr), the Galaxy Training Network and SciLifeLab, harmonized with Bioschemas and the TRX metadata model[@trx_2026].
- It is **interactive**: it answers SPARQL queries, and questions in plain language through an MCP server with interactive widgets and a chat agent.
- It is **demonstrated end to end**: an experimental public endpoint with example queries, updated every week by a pipeline that reports and repairs its own failures. This deployment has no long-term hosting: it shows the complete pipeline, from the harvest to a public service.

# Sources and harmonization

## Source registries

The knowledge graph integrates training materials and events from three sources:

- [ELIXIR TeSS](https://tess.elixir-europe.org/)[@beard_tess_2020] aggregates courses, events and materials from many providers. It includes the 828 learning resources of [Glittr.org](https://glittr.org/), so Glittr is covered through TeSS.
- The [Galaxy Training Network](https://training.galaxyproject.org/) (GTN)[@hiltemann_gtn_2023] is harvested from the JSON-LD embedded in its tutorial and slide pages, listed in its sitemap.
- The [SciLifeLab Training Portal](https://training.scilifelab.se/) is new in 2026.

TeSS and GTN describe learning resources and events with the Bioschemas[@gray_bioschemas_2017] profiles [TrainingMaterial](https://bioschemas.org/profiles/TrainingMaterial/1.0-RELEASE), [Course](https://bioschemas.org/profiles/Course/1.0-RELEASE) and [CourseInstance](https://bioschemas.org/profiles/CourseInstance/1.0-RELEASE)[@castro_bioschemas_2023].

**TeSS is harvested from its dumps.** In 2025 we crawled the JSON-LD of each material and event page of TeSS: thousands of requests, and about 30 minutes. TeSS now serves all its materials and events as two JSON-LD files (`/materials.jsonld` and `/events.jsonld`), which the harvester downloads instead. We recommend such dumps to the other training registries: their content becomes reusable in bulk without loading their servers. TeSS is behind a Cloudflare challenge that only lets through requests accepting `application/json`, so the harvester lists it in its `Accept` header. The harvester then rewrites `http://schema.org/` IRIs to `https://schema.org/`, groups the organizations named SIB under the ROR identifier of SIB, and links locations to Wikidata from their coordinates.

**SciLifeLab is harvested from its JSON API.** The SciLifeLab portal runs a fork of TeSS without the JSON-LD endpoints. It adds a catalogue of courses linked to their scheduled events, without Bioschemas markup. The harvester lists the events (including past ones) and the catalogue courses with the JSON API of the portal, fetches the record of each, and serializes them to Bioschemas JSON-LD with the same properties as the TeSS generators. SciLifeLab resources are then described like the TeSS ones, and the same SPARQL queries work on both sources.

## Mapping SciLifeLab with the TRX model

We used the TRX minimum metadata model for Training Registry eXchange[@trx_2026] to map the fields of SciLifeLab to the Bioschemas properties used by TeSS (Table 1).

| SciLifeLab field | Bioschemas property |
| --- | --- |
| Event | `schema:Course` with a `schema:CourseInstance` |
| Catalogue course | `schema:Course` without instance, that its events point to with `schema:isPartOf` |
| `start`, `end`, `presence`, `capacity` | `startDate`, `endDate`, `courseMode`, `maximumAttendeeCapacity` of the instance |
| `sponsors` | `funder` of the instance |
| `learning_objectives`, `learning_outcomes` | `teaches` |
| `prerequisites`, `tech_requirements` | `coursePrerequisites` |
| `scientific_topics` | `about`, as EDAM terms (`schema:DefinedTerm`) |
| Authors and contributors with an ORCID | `schema:Person` identified by their ORCID IRI |
| `licence` | `license`, as an SPDX IRI |

: Main mappings of the SciLifeLab fields to Bioschemas properties.

The placeholder values of the portal ("n/a", "none") and its pseudo organizations ("External", "Not listed") are dropped.

## A self-describing SPARQL endpoint

The deployment follows the practices of the SIB Swiss Institute of Bioinformatics for its public SPARQL endpoints. Example queries are stored in the endpoint as SHACL `sh:SPARQLExecutable` resources[@sib_sparql_examples], next to a VoID description of the classes and predicates, generated from the data. With these two resources, a language model can write correct SPARQL queries for a knowledge graph it was not trained on[@emonet_llm_sparql_2024; @smeros_sparql_llm_2026]. The MCP server is built on them.

# System architecture

![System architecture: the harvesters load each registry in its own named graph of the QLever endpoint, queried by the MCP server and its widgets. The source of the diagram is linked in the supplemental information.](./diagrams/system-overview.pdf)

## Knowledge graph and SPARQL endpoint

The knowledge graph is served by QLever[@bast_qlever_2017], deployed with Docker Compose. Each harvested Turtle file is loaded in its own named graph (e.g. `https://w3id.org/elixir-trainer/graph/tess_harvest`), so queries can select or compare sources. Once the endpoint is up, a job computes the VoID statistics (class and property partitions) with a SPARQL update and stores them in the `void` named graph, then loads the SPARQL examples in the `sparql-examples` named graph.

Table 2 gives the content of the graph on 24 November 2026.

| Source | Triples | Courses | Course instances | Learning resources | Persons | Organizations |
| ------- | ---: | ---: | ---: | ---: | ---: | ---: |
| TeSS | 564,290 | 10,596 | 10,596 | 4,629 | 21,009 | 27,153 |
| SciLifeLab | 6,786 | 141 | 119 | 0 | 57 | 340 |
| GTN | 5,928 | 0 | 0 | 137 | 118 | 31 |

: Content of the knowledge graph per source, on the public endpoint on 24 November 2026. TeSS also contains 6,204 `schema:Event` that are not courses. Persons and organizations without a persistent identifier are counted once per record mentioning them.

## User stories as SPARQL examples

The graph uses the schema.org and Bioschemas vocabularies, with the `https://schema.org/` namespace everywhere. We revisited the user stories defined in 2025 and turned them into 24 SPARQL query examples, stored in `docs/sparql-examples.ttl`. They cover questions such as the upcoming courses of an organization, the Bioconductor courses and materials on single-cell sequencing, the learning resources using a package (e.g. scanpy), the instructors of courses in a country, and the number of courses each provider organized in a year. One example is federated with Wikidata: from the ROR identifier of the organization of a contributor, it checks whether the organization belongs to an ELIXIR node.

The examples have two uses. They document the graph for people writing queries, and they are the main context given to the agent to write new queries.

## MCP server

The MCP server is built with the MCP Python SDK v2. It is served with the Streamable HTTP transport on `/mcp`, or with STDIO for local clients. Its three SPARQL tools follow the steps a person takes to write a query:

1. `get_sparql_examples` returns the query examples relevant to a question.
2. `get_sparql_schema` returns the schema of the classes relevant to some concepts: their predicates and the types of their values, as ShEx.
3. `execute_sparql_query` runs a SELECT or ASK query on the endpoint, and returns the first 50 rows.

The examples and the schemas of the classes are loaded at startup from their named graphs, and indexed in an embedded LanceDB vector store. They are searched with hybrid search: dense vectors and BM25 full-text search, fused with Reciprocal Rank Fusion[@cormack_rrf_2009]. The embeddings are generated with `intfloat/multilingual-e5-small` (MIT, about 100 languages), quantized to int8 and run with ONNX by fastembed, without GPU. The model is multilingual, so questions can be asked in other languages than English.

## Interactive widgets and chat agent

Three tools are MCP Apps: they return data to the model, and an interactive HTML view to the user, rendered by the client in a sandboxed frame:

- `show_trainings`: the upcoming courses and the learning resources of an organization, with filters.
- `show_instructors_map`: a map of the instructors by country, filterable by topic, mode, provider and date.
- `show_courses_by_organization`: a bar chart of the courses per organization and course mode, by year.

Each widget is a self-contained HTML file speaking the MCP Apps protocol over `postMessage`, without SDK or build step. The model receives a text summary of what is shown and the SPARQL query used. All tools are annotated as read-only.

The same application serves a chat agent on `/chat` (AG-UI protocol) and a chat UI on `/`, which renders the widgets. The agent is built with Pydantic AI, uses the instructions and tools of the MCP server, and runs with any OpenAI-compatible endpoint. The public deployment uses open-weight models (e.g. DeepSeek and Mistral) through OpenRouter.

## Self-repairing weekly update

![Weekly update of the knowledge graph, and repair of its failures. The source of the diagram is linked in the supplemental information.](./diagrams/self-repair.pdf)

A cron job on the server updates the knowledge graph every Sunday with `scripts/weekly-update.sh` (Figure 2). Each source is harvested in a staging directory, and only replaces its previous file if the harvest is valid: not empty, and at least half the triples of the previous one. A failing source keeps its previous data, and the other sources are still updated. The index is rebuilt from scratch while the current one keeps serving, then swapped in, and rolled back if QLever is not healthy. The downtime is a few seconds, and there is no incremental update logic to maintain.

Harvesters break when the registries change their APIs, markup or access rules. Each failure opens a GitHub issue with the error, the traceback and the end of the log, deduplicated by a fingerprint of the failure. The issues are opened by a dedicated GitHub App, and start the `fix-harvest` GitHub Actions workflow: Claude Code reproduces the failure, finds its root cause, and makes the smallest fix, checked with the linter, the type checker and a new harvest of the failing source. The workflow opens a pull request for the maintainers to review. If the cause is not in the code (a registry down, a network issue), Claude explains it in a comment on the issue instead. Merged fixes are deployed by the next update.

The harvested content and the logs are untrusted input, which could attempt prompt injection. Only issues opened by the GitHub App start the workflow, and Claude can only read and edit files and run `uv`: it has no access to git, to the GitHub token or to the secrets, and a separate step opens the pull request. The `main` branch requires a pull request with one approval, so no fix is deployed without review. The repository is public, so the logs copied in the issues must not contain secrets.

# Hosting the service

The public deployment is an experimental demonstrator, without long-term hosting. This section describes what a maintained deployment would enable, what it would require, and how it could be extended.

## What it enables

The service reads the registries and does not replace them: trainings are still registered and curated in TeSS. Next to TeSS, it enables:

- **Questions across records and registries.** The TeSS search covers one type of record at a time. The graph joins materials, courses, people and organizations, and aggregates them: the instructors of a topic by country, or the courses per provider and year.
- **Access for AI agents.** Any assistant supporting MCP answers questions on trainings from the current content of the registries, with links to the records and the query used, instead of from what the model memorized.
- **A measure of the quality of the metadata.** Each gap is one SPARQL query, which returns the records to fix and can be grouped by provider (Table 3), for curators and content providers to act on.

It adds no load on TeSS: it reads two dump files a week.

| Records of the TeSS graph | Property | Records with a value | Share |
| --- | --- | ---: | ---: |
| Learning resources (4,629) | License | 1,907 | 41% |
| | Topic (`schema:about`) | 2,340 | 51% |
| | Author | 3,215 | 69% |
| Courses (10,596) | Description | 9,298 | 88% |
| | Topic (`schema:about`) | 2,518 | 24% |
| | Instructor | 1,706 | 16% |

: Completeness of the TeSS metadata in the knowledge graph on 24 November 2026, each computed with one SPARQL query.

The identifiers show the same gap. 1,629 persons are identified by their ORCID, and the 19,495 other mentions of a person only have a name. The 27,497 mentions of an organization carry 2,025 distinct names, and one ROR identifier (SIB, added by our harvester).

The service has limits:

- It is read-only: it does not register, edit or curate trainings. The corrections of the harvesters (schema.org namespace, ROR of SIB, Wikidata locations) stay in the graph.
- It is updated every week, so it can be up to 7 days behind TeSS.
- It cannot answer beyond the metadata: only 16% of the courses have an instructor, so the map of instructors is partial.
- The queries written by a language model can be wrong. The agent shows its queries, but its accuracy on the user stories is not measured yet.
- Duplicates are not merged. People without an ORCID and organizations without a ROR are counted once per mention, and 58 of the 137 GTN learning resources are also in TeSS.

## What it requires

The service runs with Docker Compose on one Linux server, without GPU: two permanent containers (QLever, and the application serving the MCP server, the agent and the chat UI), and a weekly cron job for the update. Table 4 gives the resources measured idle and with 10 clients sending requests without pause: the queries of the examples and of the widgets to the SPARQL endpoint, and calls of the 6 tools to the MCP server. Table 5 gives the corresponding server sizes.

| Component | Memory, idle | Memory, 10 clients | Requests per second, 10 clients | Disk |
| ------ | ---: | ---: | ------- | ------- |
| QLever | 0.15 GB | 1.0 GB | 70 (12 on 1 vCPU) | Image of 0.5 GB, index of 48 MB |
| Application | 0.8 GB | 1.0 GB | 28 (3 on 1 vCPU) | Image of 0.9 GB, model of 135 MB |
| Oxigraph, instead of QLever | 0.08 GB | 0.9 GB | 7, on 10 cores | Image of 54 MB, store of 108 MB |

: Resources used by the service, measured on 25 November 2026 with Docker on a laptop (Apple M4 Max, 14 cores) with a copy of the graph (about 570,000 triples). The cache of QLever was emptied between rounds of queries, and the example federated with Wikidata was left out.

| | Strict minimum | Recommended |
| ------ | ------- | ------- |
| Use | Fewer than 10 concurrent users | About 10 concurrent users, more registries |
| vCPU | 2 | 4 |
| Memory | 4 GB | 8 GB |
| Disk | 10 GB | 20 GB |

: Server requirements.

With 10 clients, the two containers stay under 2.1 GB of memory together, and the service uses about 2 GB of disk: the rest of the minimum is for the system, the weekly harvest and the build of the images. With each container limited to 1 vCPU and 1.5 GB, every request of the 10 clients succeeded, with a median response time of 0.5 s for the queries and 3 s for the tool calls. Users of the chat send fewer requests, since each one waits for the language model.

One of the 24 examples was left out of these measurements: as written, the upcoming courses of an organization take 10 s and 5.6 GB in QLever, which the recommended memory covers. The query of the `show_trainings` widget answers the same question with 0.4 GB.

Oxigraph could replace QLever, without lowering these requirements. On the same data and queries, it uses less memory idle and about as much with 10 clients, and it is about 10 times slower while using all the cores (one example takes 19 s). It does not run the 4 examples using QLever extensions, and answers the example that exhausts the memory of QLever in 0.4 s.

The other running costs are:

- **Language model of the chat agent**: about 0.02 euro cent per request with the default open-weight model (`deepseek/deepseek-v4.1-flash-1017` through OpenRouter), so about 0.20 EUR per 1,000 requests. The agent is optional: the MCP server and the SPARQL endpoint call no language model.
- **Repair pipeline**: GitHub Actions and the Claude subscription of a maintainer, only when an update fails.
- **Maintenance**: review of the pull requests of the repair pipeline, and of the SPARQL examples when the registries change their metadata.

## Possible extensions

### Serverless hosting

If adding and maintaining a server is too expensive, a lighter and cheaper option could be explored: hosting the triplestore on Cloudflare. [oxigraph-cloudflare-webworker](https://github.com/JervenBolleman/oxigraph-cloudflare-webworker) loads an RDF file from a static website into an in-memory Oxigraph store running in a Cloudflare Worker, and serves it as a read-only SPARQL endpoint[@bolleman_oxigraph_cloudflare_2026]. [rete](https://github.com/caviri/rete) stores a graph in one file on a static host, queried with SPARQL without a database server. Both are not mature yet, and mainly work for small knowledge graphs. The application serving the MCP server would still need a host.

### Metadata enrichment

The graph shows where the metadata is incomplete: a topic is given for 51% of the learning resources and 24% of the courses of TeSS, while 88% of the courses have a description (Table 3). A language model could fill part of this gap, by classifying the records by topic from their title and description, and by aligning these topics and the existing keywords with the terms of the EDAM ontology.

Such enrichment is only valuable if it reaches the upstream TeSS platform: kept in the graph, it would diverge from the registry and only benefit the users of this service. TeSS already stores [edit suggestions](https://github.com/ElixirTeSS/TeSS/blob/master/app/models/edit_suggestion.rb) of EDAM topics on its records, which a curator accepts or rejects. Proposing the enrichments there would keep a human review of each change.

## Acknowledgements

We thank the organizers of the BioHackathon Europe 2026 for the event, and for the travel support of some of the authors. We thank Alma Nilsson, Maria Doyle, Sebastian Lobentanzer, and Project 6 for their suggestions, help and inspiration.

## Supplemental information

- Experimental public deployment
  - SPARQL endpoint: <https://biosoda.unil.ch/elixir-trainer/sparql>
  - MCP server: <https://biosoda.unil.ch/elixir-trainer/mcp>
  - Chat UI that uses the MCP server: <https://biosoda.unil.ch/elixir-trainer>
- [GitHub repository](https://github.com/elixir-europe-training/ELIXIR-trainer)

## References
