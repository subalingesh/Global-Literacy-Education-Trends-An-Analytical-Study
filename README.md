# Global-Literacy-Education-Trends-An-Analytical-Study
This project leverages SQL, Python, and Power BI to analyze a century of global education data. It explores generational literacy gaps, schooling efficiency, absolute illiterate populations, and the devastating impact of historical crises on global learning trajectories.

While macro-level statistics often paint a broad picture of global educational improvement, this project digs deeper to uncover the structural, demographic, and geopolitical realities behind the numbers. By processing historical data spanning multiple decades, this dashboard exposes exactly where educational policies are succeeding and where vulnerable populations are being left behind.

Tech Stack & Data Architecture
Data Engineering & Processing: Python and SQL served as the core data transformation engine. Utilizing libraries such as Pandas, PyMySQL, and SQLAlchemy, raw socio-economic datasets were extracted, cleaned, and merged. Advanced SQL queries—including Common Table Expressions (CTEs) and complex aggregations—were executed to engineer features, calculate historical growth rates, and cross-analyze literacy with GDP prior to visualization.

Data Visualization & Analytics: Power BI was utilized to build the interactive reporting layer. By feeding meticulously pre-processed SQL/Python datasets directly into Power BI, the dashboard leverages native analytical features—such as spatial maps, small multiples, conditional formatting, and X-axis constant lines for crisis mapping—to build a compelling narrative without the need for additional DAX modeling.

Key Analytical Dimensions
Historical Trends & Leaderboards: A century-long comparative analysis of literate versus illiterate populations, featuring dynamic leaderboards that highlight the world's fastest-improving nations alongside those suffering from severe educational stagnation.

Generational & Gender Gaps: Deep-dive comparisons between adult and youth (15–24) literacy rates to measure the real-time efficacy of modern educational reforms. The project also tracks the narrowing—or widening—of the youth gender gap across different global regions.

The Efficiency of Schooling: A critical cross-analysis of average schooling years versus actual literacy outcomes. This isolates specific education systems where classroom attendance fails to effectively translate into foundational reading and writing skills, particularly in lower-GDP nations.

The Human Scale of Illiteracy: Shifting the analytical perspective from percentages to absolute human volume. By cross-analyzing national rates with total populations, the dashboard identifies massive demographic centers that require urgent educational infrastructure.

The Impact of Geopolitical Crises: Visual mapping of major historical events (e.g., the 1994 Rwandan Genocide, the Syrian Civil War) directly onto literacy timelines. This section definitively proves how conflicts and regime changes create "lost generations" by halting or violently reversing educational momentum.
