# RAG Platform --- Test Coverage Matrix

## Purpose

Map implemented milestones/components to test levels and important
concerns. This matrix is a coverage plan, not a claim that every listed
test exists or currently passes. Update status from repository
inspection and actual validation evidence.

## Matrix

  -------------------------------------------------------------------------------------------------------------
  Component / milestone   Unit tests                Integration / API     Key concerns           Status
                                                    tests                                        
  ----------------------- ------------------------- --------------------- ---------------------- --------------
  Ingestion/connectors    File selection, metadata  Ingestion workflow    Supported files,       Update per run
                          mapping                                         source metadata,       
                                                                          errors                 

  Parsing                 Parser output/error cases Parsing pipeline      Format handling,       Update per run
                                                                          malformed files,       
                                                                          metadata               

  Chunking                Boundaries, size, overlap Parse-to-chunk flow   Content preservation,  Update per run
                                                                          metadata, IDs          

  Embeddings (M4)         Output shape/interface    Embed/index workflow  Dimensions, batching,  Update per run
                                                                          contract               

  Indexing (M5)           Index lifecycle           Initial/incremental   Upsert, update/delete, Update per run
                          operations                indexing              metadata               

  Query API (M6)          Request                   `/health`, `/query`   Contracts, status      Update per run
                          validation/service                              codes, errors          

  Query Understanding     Rule/LLM parsing/routing  QueryService          Routing, fallback,     Update per run
  (M7)                                              integration           malformed output       

  Hybrid Retrieval (M8)   Dense/sparse/merge logic  Retrieval integration Ranking, filters, no   Update per run
                                                                          results                

  Reranking (M9)          Candidate order/adapter   Retrieval → reranking Top-k, relevance,      Update per run
                                                                          empty candidates       

  Context Assembly (M10)  Selection/format/limits   Reranking →           Context bounds,        Update per run
                                                    ContextPackage        metadata, empty        
                                                                          context                

  Generation              Contract and prompt tests AnswerGenerator       Query/context/config   Update per run
  contracts/prompt (M11)                            integration           mapping                

  OpenAI adapter (M11)    Mock SDK                  Live provider smoke   Auth, model params,    Update per run
                          success/error/usage       test                  response, usage        

  Gemini adapter (M11)    Mock SDK mapping/errors   Optional live Gemini  Provider-neutral       Update per run
                                                    test                  contract               

  Generation API (M11)    Mocked service behavior   Full `/query` with    Provider wiring,       Update per run
                                                    generation            errors, metadata       

  Citations (M12)         Source mapping/formatting Context-to-answer     Traceable, valid,      Validate when
                                                    citation flow         grounded references    implemented

  Full RAG pipeline       Regression/component      API end-to-end        Contract continuity,   Update per run
                          tests                                           failures               

  Grounding/unsupported   Deterministic checks      Live/evaluator checks Evidence-supported     Update per run
  queries                 where possible                                  answer, abstention     
  -------------------------------------------------------------------------------------------------------------

## Updating the Matrix

After each milestone, confirm test files exist, run validation, record
results/evidence, update status based on actual execution, and note
gaps/deferred tests.

## Limitations and Deferred Work

Passing unit/integration tests does not prove production readiness or
answer quality for all queries. Potential future work: coverage
thresholds, load/performance testing, broad answer evaluation,
authorization security tests, provider resilience/rate-limit tests, and
CI enforcement.
