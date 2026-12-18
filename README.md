# AlignerTool

Interactive page accompanying the article *A Rapid Characterisation Framework for As-Received Clear Aligner Thermoplastics: Why Multilayer Sheets Outperform Monolayers* (Delgado, Kehyaian and Fernández-Blázquez).

- **Users (clinicians):** open `AlignerTool.html` in any web browser. No installation or internet connection is required. Data stay in the browser; use *Save (JSON)* to keep a case and *Export CSV* to open it in Excel.
- **Developers:** edit `AlignerTool.Rmd` in RStudio and click **Knit** (requires the `rmarkdown` package). The material database is the `DB` array at the top of the script block.

Contents: (1) material comparison against the design targets proposed in the article, (2) treatment planner (bending strain, maximum activation, relative initial force, stiffness loss at 37 °C), (3) treatment-efficiency audit (accuracy of planned vs achieved tooth movements, Kravitz et al. 2009).

For material comparison and education only. Not a medical device. MIT License.
