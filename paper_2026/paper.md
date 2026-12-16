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

Training registries such as ELIXIR TeSS, Glittr.org and the SciLifeLab Training Portal describe thousands of training materials, events and contributors in the life sciences. Each registry publishes these metadata on its own website, each offering its own search. These, however, offer no way of answering questions that span multiple record types and/or registries, for example, "Who teaches single-cell sequencing courses in Switzerland?" or "Which providers organized the largest number of online courses last year?". Additionally, no structured access to the training metadata is currently available for AI agents, which means these systems can only answer questions about training based on what they memorized.

The Training Resources AI-driveN Exploration Repository (TRAINER) continues the work of BioHackathon Europe 2025 [@panouris_2025], and delivers the metadata of three registries in one public knowledge graph, usable by people and by AI agents:

- It **integrates** TeSS (which includes Glittr), the Galaxy Training Network and SciLifeLab, harmonized with Bioschemas and the TRX (Training Registry eXchange) metadata model [@trx_2026].
- It is **interactive**: it answers SPARQL queries, and questions in plain language via an MCP server with interactive widgets and a chat agent.
- It is **demonstrated end to end**: an experimental public endpoint with example queries, updated weekly by a pipeline that reports and repairs its own failures. While this deployment has no long-term hosting, it showcases the complete pipeline, from the harvest of the data to a public service.

# Sources and harmonization

## Source registries

The knowledge graph integrates metadata on training materials and events from three sources:

- [ELIXIR TeSS](https://tess.elixir-europe.org/) [@beard_tess_2020] aggregates courses, events and materials from many providers. It includes the 828 learning resources of [Glittr.org](https://glittr.org/), so Glittr is covered through TeSS.
- The [Galaxy Training Network](https://training.galaxyproject.org/) (GTN) [@hiltemann_gtn_2023] is harvested from the JSON-LD embedded in its tutorial and slide pages, listed in its sitemap.
- The [SciLifeLab Training Portal](https://training.scilifelab.se/) is new in 2026.

TeSS and GTN describe learning resources and events with the Bioschemas [@gray_bioschemas_2017] profiles [TrainingMaterial](https://bioschemas.org/profiles/TrainingMaterial/1.0-RELEASE), [Course](https://bioschemas.org/profiles/Course/1.0-RELEASE) and [CourseInstance](https://bioschemas.org/profiles/CourseInstance/1.0-RELEASE) [@castro_bioschemas_2023].

**TeSS is harvested from its dumps.** In 2025 we crawled the JSON-LD of each material and event page of TeSS; this required sending thousands of requests, and took about 30 minutes. As TeSS now serves all its materials and events as two JSON-LD files (`/materials.jsonld` and `/events.jsonld`), the harvester downloads these files instead. We recommend offering such dumps to the other training registries in order to make their content reusable in bulk without loading their servers. TeSS is behind a Cloudflare challenge that only lets through requests accepting `application/json`, so the harvester lists it in its `Accept` header. The harvester then rewrites `http://schema.org/` IRIs to `https://schema.org/`, groups the organizations named "SIB" under the ROR identifier of the SIB Swiss Institute of Bioinformatics (SIB), and links locations to Wikidata from their coordinates.

**SciLifeLab is harvested from its JSON API.** The SciLifeLab portal runs a fork of TeSS without the JSON-LD endpoints. It adds a catalogue of courses linked to their scheduled events, without Bioschemas markup. The harvester lists the events (including past ones) and the catalogue courses with the JSON API of the portal, fetches the record of each, and serializes them to Bioschemas JSON-LD with the same properties as the TeSS generators. SciLifeLab resources are then described like the TeSS ones, and the same SPARQL queries work on both sources.

## Mapping SciLifeLab with the TRX model

We used the minimum metadata model for Training Registry eXchange (TRX) [@trx_2026] to map the fields of SciLifeLab to the Bioschemas properties used by TeSS (Table 1).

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

The deployment follows the practices of the SIB Swiss Institute of Bioinformatics for its public SPARQL endpoints. The endpoint therefore stores:

- example queries as SHACL `sh:SPARQLExecutable` resources [@sib_sparql_examples], and
- a VoID description of the classes and predicates that is generated from the data.

These two resources enable a large language model (LLM) to write correct SPARQL queries for a knowledge graph it was not trained on [@emonet_llm_sparql_2024; @smeros_sparql_llm_2026]. They provide the basis on which the MCP server is built.

# System architecture

![System architecture: the harvesters load each registry in its own named graph of the QLever endpoint, queried by the MCP server and its widgets. The source of the diagram is linked in the supplemental information.](./diagrams/system-overview.pdf)

## Knowledge graph and SPARQL endpoint

The knowledge graph is served by QLever [@bast_qlever_2017], which is deployed using Docker Compose. Each harvested Turtle file is loaded in its own named graph (e.g. `https://w3id.org/elixir-trainer/graph/tess_harvest`), so queries can select or compare sources. Once the endpoint is up, a job computes the VoID statistics (class and property partitions) with a SPARQL update and stores them in the `void` named graph, then loads the SPARQL examples in the `sparql-examples` named graph.

Table 2 gives the content of the graph on the 24th November 2026.

| Source | Triples | Courses | Course instances | Learning resources | Persons | Organizations |
| ------- | ---: | ---: | ---: | ---: | ---: | ---: |
| TeSS | 564,290 | 10,596 | 10,596 | 4,629 | 21,009 | 27,153 |
| SciLifeLab | 6,786 | 141 | 119 | 0 | 57 | 340 |
| GTN | 5,928 | 0 | 0 | 137 | 118 | 31 |

: Content of the knowledge graph per source, on the public endpoint on the 24th November 2026. TeSS also contains 6,204 `schema:Event` that are not courses. Persons and organizations without a persistent identifier are counted once per record mentioning them.

## User stories as SPARQL examples

The graph uses the schema.org and Bioschemas vocabularies, with the `https://schema.org/` namespace everywhere. We revisited the user stories defined in 2025 and turned them into 24 SPARQL query examples, stored in `docs/sparql-examples.ttl`. They cover questions about the upcoming courses of an organization, the Bioconductor courses and materials on single-cell sequencing, the learning resources using a particular package (e.g. scanpy), the instructors of courses in a particular country, and the number of courses each provider organized in a year. One example is federated with Wikidata: from the ROR identifier of the organization of a contributor, it checks whether the organization belongs to an ELIXIR node.

These  SPARQL query examples have two uses. They document the graph for people writing new queries, while  also providing agents with the context they need to write new queries.

## MCP server and SPARQL tools

The MCP server is built with the MCP Python SDK v2. It is served with the Streamable HTTP transport at `/mcp`, or with STDIO for local clients. It offers six tools in total, of which three tools are standard MCP tools that return structured data from the SPARQL endpoint, while three tools are MCP Apps, as described in the next section. All tools are annotated as read-only.

Three tools utilise the SPARQL endpoint and follow the steps a person takes to write a query:

1. `get_sparql_examples` returns the query examples relevant to a question.
2. `get_sparql_schema` returns in the ShEx format the schema of the classes relevant to some concepts, i.e. their predicates and the types of their values.
3. `execute_sparql_query` runs a SELECT or ASK query on the SPARQL endpoint, and returns the first 50 rows.

The examples and the schemas of the classes are loaded at startup from their named graphs, and indexed in an embedded LanceDB vector store. They are searched with hybrid search: dense vectors and BM25 full-text search, fused with Reciprocal Rank Fusion [@cormack_rrf_2009]. The embeddings are generated with `intfloat/multilingual-e5-small` (MIT, about 100 languages), quantized to int8 and run with ONNX by fastembed, without GPU. As the model is multilingual, questions can be asked in languages other than English.

## Interactive widgets and a chat UI

Three tools offered by the MCP server are MCP Apps. They return data to the model, and to the user an interactive HTML view, which is rendered by the client in a sandboxed frame. The following MCP Apps were implemented:

- `show_trainings`: the upcoming courses and the learning resources of an organization, with filters.
- `show_instructors_map`: a map of the instructors by country, filterable by topic, mode, provider and date.
- `show_courses_by_organization`: a bar chart of the courses per organization and course mode, by year.

Each widget is a self-contained HTML file that speaks the MCP Apps protocol over the `postMessage` channel, without an SDK or a build step. The model receives a text summary of what is shown and the SPARQL query used.


The same application that serves the MCP server also serves a chat agent at `/chat` (AG-UI protocol), which uses the instructions and tools of the MCP server. The agent is built with Pydantic AI and runs with any OpenAI-compatible endpoint. The public deployment uses open-weight models (e.g. DeepSeek and Mistral) through OpenRouter. The agent also powers a chat user interface (UI) that is served at `/`. In addition to its LLM chat functionalities, it supports rendering of MCP server's interactive widgets.

## Self-repairing weekly update

![Weekly update of the knowledge graph, and repair of its failures. The source of the diagram is linked in the supplemental information.](./diagrams/self-repair.pdf)

A cron job on the server updates the knowledge graph every Sunday with `scripts/weekly-update.sh` (Figure 2). Each source is harvested in a staging directory, and only replaces its previous file if the harvest is valid, i.e. it is not empty, and has at least half the triples of the previous one. A failing source keeps its previous data, and the other sources are still updated. The index is rebuilt from scratch, but the current one continues to be served in the meantime. The rebuilt index is then swapped in, and rolled back if QLever is not healthy. The downtime is a few seconds, and there is no incremental update logic to maintain.

Harvesters can break when the registries change their APIs, markup or acces s rules. Each failure opens a GitHub issue with the error, the traceback and the end of the log, deduplicated by a fingerprint of the failure. A dedicated GitHub App opens the issues, and starts the `fix-harvest` GitHub Actions workflow that spins up a Claude Code agent. The agent reproduces the failure, finds its root cause, and makes the smallest fix, which is checked with the linter, the type checker and a new harvest of the failing source. The workflow then opens a pull request for the maintainers to review. If the cause is not in the code, but it due to e.g. a registry downtime or a network issue, the agent explains it in a comment on the issue instead. Merged fixes are deployed by the next update.

The harvested content and the logs are untrusted input, which could attempt a prompt injection. Only issues opened by the GitHub App can start the workflow, and the Claude Code agent has limited permissions, i.e. it can only read and edit files, and run `uv`. It has no access to git, to the GitHub token or to the secrets, and a separate step opens the pull request. The `main` branch requires a pull request with one approval, so no fix is deployed without review. The repository is public, so the logs copied in the issues must not contain any secrets.

# Hosting the service

The public deployment is an experimental demonstrator, without long-term hosting. This section describes what a maintained deployment would enable, what it would require, and how it could be extended.

## What it enables

The demonstrator service reads the registries and does not replace them. In this way, trainings are still registered and curated in TeSS. As a service that complements TeSS, it enables:

- **Questions across records and registries.** The TeSS search covers one type of record at a time. The graph joins materials, courses, people and organizations, and aggregates them: the instructors of a topic by country, or the courses per provider and year.
- **Structured access for AI agents.** It allows any assistant supporting MCP to answer questions on trainings from the current content of the registries, with links to the records and the query used, instead of from what the LLM memorized.
- **A measure of the quality of the metadata.** Each gap in the data can be uncovered with a single SPARQL query, which returns the records to fix and can be grouped by provider (Table 3). It provides data ready for curators and content providers to act on.

It creates no additional load on TeSS as it only reads two dump files per week.

| Records of the TeSS graph | Property | Records with a value | Share |
| --- | --- | ---: | ---: |
| Learning resources (4,629) | License | 1,907 | 41% |
| | Topic (`schema:about`) | 2,340 | 51% |
| | Author | 3,215 | 69% |
| Courses (10,596) | Description | 9,298 | 88% |
| | Topic (`schema:about`) | 2,518 | 24% |
| | Instructor | 1,706 | 16% |

: Completeness of the TeSS metadata in the knowledge graph on the 24th November 2026, each computed with one SPARQL query.

The identifiers show the same gap. 1,629 persons are identified by their ORCID, and the 19,495 other mentions of a person only have a name. The 27,497 mentions of an organization carry 2,025 distinct names, and one ROR identifier (SIB, added by our harvester).

Nevertheless, the service also has some limitations to be considered:

- It is read-only, this means it does not register, edit or curate training data. Any metadata corrections made by the harvesters (e.g. schema.org namespace, ROR of SIB, Wikidata locations) stay in the knowledge graph and do not reach the registries.
- As it is updated weekly, it can be up to 7 days behind TeSS.
- It cannot answer questions beyond the metadata. For example, as only 16% of the courses have an instructor, the map of instructors is partial.
- The queries written by a language model can be wrong. The agent shows its queries, but its accuracy on the user stories has not yet been measured.
- Duplicates are not merged. People without an ORCID and organizations without a ROR are counted once per mention, and 58 of the 137 GTN learning resources are also in TeSS.

## What it requires

The service runs with Docker Compose on one Linux server, without GPU. It encompasses two permanent containers (QLever, and the application serving the MCP server, the chat agent and the chat UI), and a weekly cron job for the update. Table 4 shows the resources used measured idle and with 10 clients sending requests without pause: the queries of the examples and of the widgets to the SPARQL endpoint, and calls of the 6 tools to the MCP server. Table 5 gives the corresponding server sizes.

| Component | Memory, idle | Memory, 10 clients | Requests per second, 10 clients | Disk |
| ------ | ---: | ---: | ------- | ------- |
| QLever | 0.15 GB | 1.0 GB | 70 (12 on 1 vCPU) | Image of 0.5 GB, index of 48 MB |
| Application | 0.8 GB | 1.0 GB | 28 (3 on 1 vCPU) | Image of 0.9 GB, model of 135 MB |
| Oxigraph, instead of QLever | 0.08 GB | 0.9 GB | 7, on 10 cores | Image of 54 MB, store of 108 MB |

: Resources used by the service, measured on the 25th November 2026 with Docker on a laptop (Apple M4 Max, 14 cores) with a copy of the graph (about 570,000 triples). The cache of QLever was emptied between rounds of queries, and the example federated with Wikidata was left out.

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

Other running costs are:

- **Language model of the chat agent**: about 0.02 euro cent per request with the default open-weight model (`deepseek/deepseek-v4.1-flash-1017` through OpenRouter), this is about 0.20 EUR per 1,000 requests. The agent is optional since the MCP server and the SPARQL endpoint call no language model.
- **Repair pipeline**: GitHub Actions and the Claude subscription of a maintainer, only when an update fails.
- **Maintenance**: review of the pull requests of the repair pipeline, and of the SPARQL examples when the registries change their metadata.

## Possible extensions

### Serverless hosting

If adding and maintaining a server is too expensive, a lighter and cheaper option could be explored: hosting the triplestore on Cloudflare. [oxigraph-cloudflare-webworker](https://github.com/JervenBolleman/oxigraph-cloudflare-webworker) loads an RDF file from a static website into an in-memory Oxigraph store running in a Cloudflare Worker, and serves it as a read-only SPARQL endpoint [@bolleman_oxigraph_cloudflare_2026]. [rete](https://github.com/caviri/rete) stores a graph in one file on a static host, queried with SPARQL without a database server. Both are not mature yet, and mainly work for small knowledge graphs. The application serving the MCP server would still need a host.

### Metadata enrichment

The knowledge graph shows where the metadata is incomplete: a topic is given for 51% of the learning resources and 24% of the courses of TeSS, while 88% of the courses have a description (Table 3). A language model could fill part of this gap, by classifying the records by topic from their title and description, and by aligning these topics and the existing keywords with the terms of the EDAM ontology.

Such enrichment is only valuable if it reaches the upstream TeSS platform: kept only in the knowledge graph, it would diverge from the registry and only benefit the users of this service. TeSS already stores [edit suggestions](https://github.com/ElixirTeSS/TeSS/blob/master/app/models/edit_suggestion.rb) of EDAM topics on its records, which a curator accepts or rejects. Proposing the enrichments there would keep a human review of each change.

## Acknowledgements

We thank the organizers of the BioHackathon Europe 2026 for the event, and for the travel support of some of the authors. We thank Alma Nilsson, Maria Doyle, Sebastian Lobentanzer, and Project 6 for their suggestions, help and inspiration.

## Supplemental information

- Experimental public deployment
  - SPARQL endpoint: <https://biosoda.unil.ch/elixir-trainer/sparql>
  - MCP server: <https://biosoda.unil.ch/elixir-trainer/mcp>
  - Chat UI that uses the MCP server: <https://biosoda.unil.ch/elixir-trainer>
- [GitHub repository](https://github.com/elixir-europe-training/ELIXIR-trainer)

## References
