# Condensed outline

Drafted 9 December 2026 from the author's dictation. This is a proposal, not yet
the accepted contents. The outline accepted by the Elsevier editors on
10 September 2026 still governs titles and headings until the author says
otherwise.

## The theme

Uncertainty is the number the inventory is tuned with. Each subject takes one
source of error in a forest carbon inventory, measures it, and shows how to
reduce it. In the author's words, the aim is "to use uncertainty as a metric to
tune and optimize the forest carbon inventory accuracy and strength, using that
metric to identify bias, to understand it, to manage it".

The book faces towards high resolution measurement. The author's words on
9 December 2026 were "facing more towards higher resolution measurement and kind
of accurate forestry".

## The narrative

The story is told by an auditor. Set by the author on 9 December 2026 in the
words "you verify a project by assessing its areas of greatest risk affecting
the accuracy of those emissions". The subjects follow the order a developer
builds the inventory, and at each one the auditor asks where the greatest risk
to the emissions figure sits.

It starts with horizontal positional accuracy, so that the allometry lines up
with the ground, the model classifies the right area and tree height is as
accurate as it can be. It carries through data processing, where each correction
follows best practice so the data is not tainted. It closes on quality assurance
and quality control, which keep the inventory free of errors and reproducible.
Data management is out of scope.

## Developer's view

The book follows the order in which a project developer builds an inventory,
from the boundary to the credit, and each step is also what a verifier checks.
Set by the author on 9 December 2026, who called it "a full stack".

## Seven subjects

Revised late on 9 December 2026 from the author's dictation. Net present value
moved inside additionality, radar moved to risk, and the guiding measure was
named. In his words, "that's your guiding star, is your uncertainty".

1. Area. Delineating the project boundary, and the horizontal error in a GPS
   fix. Draws on chapter 1.
2. Field measurement. Placing ground plots so a drifting fix still lands in the
   same cover type, at least one pixel from any other land cover, measuring
   tree height in them, and lidar over a grid as an enhanced forest inventory
   for a large area, the scale of an ART-TREES programme. Draws on chapters 4
   and 6.
3. Biomass. Allometry by species, dry weight and wood density, then prediction
   at scale. The model is calibrated and its hyperparameters tuned against the
   uncertainty measure, bringing the standard deviation down until the
   estimate passes the t-test at an acceptable uncertainty. Draws on chapters
   7, 8 and 9.
4. Classification. A model trained on the plots with lidar, terrain and
   Sentinel-2, separating forest types and not only forest from non-forest,
   with accuracy assessment. Draws on chapters 2, 10 and 15.
5. Emissions. A time series, one image a year, with the trained model applied
   backwards. The series is split into baseline emissions and reporting
   emissions. Deep learning enters here as the method built for a time series.
   Radar is added only if the optical series is poor. Draws on chapters 12 and
   17.
6. Risk. The risk check on the project, where an auditor samples, disturbance
   from beetle and wildfire, seen with radar as well as optical imagery, the
   separation of natural from human disturbance, Verra's deforestation risk
   index, and intentional and unintentional reversals. It then takes up
   buffer pools and feasible disturbance baselines, and how the price of a
   buffer pool contribution can be evaluated financially and quantitatively.
   The author placed this on 9 December 2026 in the words "that's not
   additionality, that's risk". Draws on chapter 11, chapter 19's brief and
   `chapter-briefs/risk-and-disaggregation.md`, which already records the
   reversal risk rating that sets a buffer account contribution.
7. Additionality. A short, market-informed subject. Net present value, the cost
   of site upkeep, timber markets, carbon credit markets and their price
   changes over the last ten years. No written material yet.

A short closing chapter adds the errors into one total. Draws on chapter 18.

Every subject asks the same question, how uncertain the emissions figure is,
and every reduction makes the credit a more reliable asset for the market.

## What leaves

Terrain conditioning as its own chapter, point patterns and emission factors
leave the book. Nothing is deleted; the chapter files stay where they are until
the outline is settled.

## The folder

`condensed/` is a second Quarto book built from links to the chapter files at
the repository root, so there is one copy of every chapter. Render it with
`quarto render` inside that folder.

## Open points

1. Radar is named in the title the editors hold. It has no written material
   and no data in the library. With annual time steps its role is limited to
   years with no clear optical image.
2. The time series chapter reports numbers from simulated data and needs a real
   optical time series.
3. Deep learning has no written material, and the book must build offline.
4. Registry rules on reversals and risk sit in verification tracks, so the main
   text reads without any crediting standard.
5. A model applied to earlier years has no ground plots from those years to
   check it against.
6. Whether the emission factors chapter belongs inside the emissions subject.
7. Additionality and net present value use no client project as an example.
8. The case study site. The author named the Shasta County lidar site as a
   candidate.
