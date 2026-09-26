<html>
<body>
<!--StartFragment--><html><head></head><body><h1>GYSV Tea &amp; Coffee Business Intelligence</h1><h3>SQL Analytics, Data Quality Engineering &amp; Business Intelligence Knowledge Base</h3><blockquote><p><strong>GYaaNa SAroVar (GYSV)</strong><br><strong>Technology:</strong> MySQL • SQL • MySQL Workbench<br><strong>Project Domain:</strong> Beverage Business Intelligence<br><strong>Primary Focus:</strong> Tea &amp; Coffee Analytics<br><strong>Project Type:</strong> Data Integration • Data Quality • SQL Analytics • Business Intelligence</p></blockquote><hr><h2>1. Project Identity</h2><p><strong>GYSV Tea &amp; Coffee Business Intelligence</strong> is a structured SQL-based business intelligence project developed for <strong>GYaaNa SAroVar (GYSV)</strong> to transform raw beverage datasets into an analytical environment suitable for product, pricing, brand, category, revenue, rating, marketplace, and operational analysis.</p><p>The project demonstrates how a business-oriented SQL workflow can progress from multiple raw source tables to a consolidated analytical dataset.</p><h3>Core transformation</h3><pre><code class="language-text">Raw Beverage Data
       │
       ▼
Source Table Inspection
       │
       ▼
Schema Validation
       │
       ▼
Data Consolidation
       │
       ▼
Beverages_Data_View
       │
       ▼
Data Quality Checks
       │
       ▼
Duplicate Detection
       │
       ▼
Beverages_Clean
       │
       ▼
Tea &amp; Coffee Filtering
       │
       ▼
Tea_Coffee_Analysis
       │
       ▼
Category-Level Intelligence
       │
       ▼
Indexes + Validation
       │
       ▼
Business Insights
</code></pre><p>The project is intentionally designed as a <strong>SQL-first analytical system</strong>, before extending the same business domain into advanced platforms such as Microsoft Fabric and Power BI.</p><hr><h1>2. Purpose of This Wiki</h1><p>This Wiki acts as the project's technical knowledge base.</p><p>It documents:</p><ul><li><p>why the project was created</p></li><li><p>how the database was structured</p></li><li><p>how source data was consolidated</p></li><li><p>how data quality was evaluated</p></li><li><p>how duplicate records were handled</p></li><li><p>how Tea and Coffee products were analyzed</p></li><li><p>how analytical metrics were generated</p></li><li><p>how SQL window functions were applied</p></li><li><p>how category-level calculations were created</p></li><li><p>how SQL performance was considered</p></li><li><p>how Safe Update Mode affected data modification</p></li><li><p>how the final analytical table was validated</p></li><li><p>how the project can evolve into a larger BI platform</p></li></ul><p>This documentation is intentionally separated from the README so that the repository can retain a concise project overview while the Wiki contains deeper technical documentation. GitHub recommends this separation for longer-form project documentation.</p><hr><h1>3. Business Context</h1><p>The beverage dataset contains information covering products, companies, brands, pricing, ratings, reviews, health attributes, sellers, marketplaces, geographic information, manufacturing information, order information, revenue, units sold, profit margin, and returns.</p><p>The project focuses specifically on:</p><h3>Tea</h3><p>Tea products are analyzed across:</p><ul><li><p>selling price</p></li><li><p>MRP</p></li><li><p>discount</p></li><li><p>rating</p></li><li><p>reviews</p></li><li><p>brand</p></li><li><p>product</p></li><li><p>weight</p></li><li><p>revenue</p></li><li><p>units sold</p></li><li><p>profit margin</p></li><li><p>return rate</p></li><li><p>marketplace</p></li><li><p>geography</p></li></ul><h3>Coffee</h3><p>Coffee products are analyzed using the same analytical dimensions, allowing Tea and Coffee to be examined within a common business intelligence framework.</p><hr><h1>4. Analytical Philosophy</h1><p>The project follows a simple principle:</p><blockquote><p><strong>Do not analyze unreliable data directly.</strong></p></blockquote><p>Instead, the workflow separates:</p><pre><code class="language-text">Discovery
→ Validation
→ Cleaning
→ Transformation
→ Analysis
→ Optimization
→ Validation
</code></pre><p>This creates a clear distinction between:</p><h3>Source Data</h3><p>The original business records.</p><h3>Clean Data</h3><p>Records that have passed the project's basic quality controls.</p><h3>Analytical Data</h3><p>A specialized dataset containing Tea and Coffee information together with derived business metrics and category-level intelligence.</p><hr><h1>5. Data Architecture</h1><p>The project contains three important analytical layers.</p><h2>Layer 1 — Source Layer</h2><p>The source environment contains multiple beverage tables:</p><pre><code class="language-text">beverages_chunk_001
beverages_chunk_002
beverages_chunk_003
beverages_chunk_004
</code></pre><p>The SQL project first inspects these tables before combining them.</p><hr><h2>Layer 2 — Consolidation Layer</h2><p>The source tables are combined into:</p><pre><code class="language-text">Beverages_Data_View
</code></pre><p>The project uses <code inline="">UNION ALL</code> to consolidate the source chunks into a single logical view.</p><p>Conceptually:</p><pre><code class="language-text">Chunk 001 ─┐
Chunk 002 ─┤
Chunk 003 ─┼──► Beverages_Data_View
Chunk 004 ─┘
</code></pre><p>This provides one logical access point for subsequent validation and cleaning operations.</p><hr><h2>Layer 3 — Clean Analytical Layer</h2><p>The cleaned dataset is represented by:</p><pre><code class="language-text">Beverages_Clean
</code></pre><p>The project then creates the business-focused table:</p><pre><code class="language-text">Tea_Coffee_Analysis
</code></pre><p>This table becomes the primary analytical structure for Tea and Coffee business analysis.</p><hr><h1>6. Data Flow Model</h1><p>The complete data flow can be represented as:</p><pre><code class="language-text">┌─────────────────────────────┐
│     Raw Beverage Tables     │
│  001 | 002 | 003 | 004     │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│   Schema / Structure Check  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│     UNION ALL Integration   │
│    Beverages_Data_View      │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│       Data Validation       │
│   NULLs / Duplicates / QA   │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│       Beverages_Clean       │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│      Tea + Coffee Scope     │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│    Tea_Coffee_Analysis      │
└──────────────┬──────────────┘
               │
       ┌───────┼────────┐
       ▼       ▼        ▼
   Pricing  Rating   Revenue
       │       │        │
       └───────┼────────┘
               ▼
       Category Intelligence
               │
               ▼
       Business Analysis
</code></pre><hr><h1>7. Source Data Investigation</h1><p>Before performing business analysis, the project investigates the database structure.</p><p>The initial exploration includes:</p><ul><li><p>selecting the active database</p></li><li><p>listing databases</p></li><li><p>listing tables</p></li><li><p>sampling source records</p></li><li><p>describing source tables</p></li><li><p>inspecting column metadata</p></li></ul><p>The SQL project also queries <code inline="">information_schema.columns</code> to inspect the structure of the source tables.</p><p>This approach helps answer an important engineering question:</p><blockquote><p><strong>What does the dataset actually contain before we start analyzing it?</strong></p></blockquote><hr><h1>8. Data Quality Framework</h1><p>The project does not treat data quality as a single operation.</p><p>Instead, quality is evaluated through multiple checks.</p><h2>Quality dimensions</h2>
Dimension | SQL Technique
-- | --
Completeness | COUNT() / COUNT(column)
Missing values | IS NULL
Uniqueness | GROUP BY + HAVING
Duplicate records | ROW_NUMBER()
Valid categories | DISTINCT
Numerical range | MIN() / MAX()
Aggregation validity | SUM() / AVG()
Consistency | normalized comparisons using LOWER()

<hr><h1>38. Project Statement</h1><p><strong>GYSV Tea &amp; Coffee Business Intelligence</strong> demonstrates how SQL can be used as a complete analytical engineering layer—from raw-data inspection and quality validation through transformation, business analysis, category intelligence, and performance optimization.</p><p>Rather than treating SQL as only a query language, the project uses SQL as a practical framework for building a structured business intelligence dataset.</p><hr><h1>39. Organization</h1><p><strong>GYaaNa SAroVar (GYSV)</strong></p><p>This project is maintained as part of the GYSV data and analytics project portfolio.</p><p><strong>Primary technology:</strong> MySQL / SQL</p><p><strong>Project category:</strong> Data Analytics &amp; Business Intelligence</p><p><strong>Analytical domain:</strong> Tea &amp; Coffee / Beverage Business</p><hr><h1>40. Related Project Ecosystem</h1><pre><code class="language-text">GYSV Data &amp; Analytics Portfolio
│
├── GYSV Tea &amp; Coffee
│   └── SQL Business Intelligence
│
├── GYSV Beverage Intelligence
│   └── Microsoft Fabric Lakehouse
│
├── Machine Learning
│   └── Predictive Beverage Analytics
│
└── Business Intelligence
    └── Power BI Analytics
</code></pre><p>The SQL project serves as an independent analytical implementation and can also act as a conceptual foundation for later data-platform work.</p><hr><h2>Final Perspective</h2><p>The core value of this project is not a single SQL query.</p><p>It is the <strong>complete analytical workflow</strong>:</p><pre><code class="language-text">RAW DATA
   ↓
UNDERSTAND
   ↓
VALIDATE
   ↓
CLEAN
   ↓
TRANSFORM
   ↓
ANALYZE
   ↓
ENRICH
   ↓
OPTIMIZE
   ↓
VALIDATE AGAIN
   ↓
BUSINESS INTELLIGENCE
</code></pre><p>That workflow represents the central engineering philosophy behind the GYSV Tea &amp; Coffee Business Intelligence project.</p><hr><h3>Documentation Note</h3><p>This Wiki describes the SQL implementation represented in the project's source SQL script. Future technologies, dashboards, machine-learning components, or automated pipelines should be documented as separate implementation stages rather than presented as completed functionality.</p></body></html><!--EndFragment-->
</body>
</html>