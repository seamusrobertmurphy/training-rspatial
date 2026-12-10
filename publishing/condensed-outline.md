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

## Eight subjects

1. Area. Delineating the project boundary, and the horizontal error in a GPS
   fix. Draws on chapter 1.
2. Plots. Placing ground plots so a drifting fix still lands in the same cover
   type, at least one pixel from any other land cover, then sampling them in
   the field. Draws on chapter 6.
3. Biomass. Allometry on the measured trees, dry weight and wood density, then
   prediction between plots from lidar and terrain models, with the lidar ebook
   and the uncertainty ebook merged in. Draws on chapters 4, 7, 8 and 9.
4. Classification. A model trained on the plots with lidar, terrain and
   Sentinel-2, separating forest types and not only forest from non-forest,
   with accuracy assessment. Draws on chapters 2, 10 and 15.
5. Emissions. The baseline and the crediting period. The model trained today is
   applied backwards to one image a year, which gives forest area by year.
   Forest area multiplied by the biomass estimate gives baseline emissions. The
   author's words were "I just call it emissions", and the subject is not named
   the cube. Draws on chapters 12 and 17.
6. Risk. The risk check on the project, where an auditor samples, disturbance
   from beetle and wildfire, the separation of natural from human disturbance,
   Verra's deforestation risk index, and intentional and unintentional
   reversals. It closes on what risk does for the market. Draws on chapter 11,
   chapter 19's brief and `chapter-briefs/risk-and-disaggregation.md`.
7. Additionality. Whether the carbon would have been kept without the project,
   taken from the project's side, as what makes a carbon project less
   attractive as a business than timber forestry. No written material yet.
8. Net present value. Wood density and dry weight, the supply chain of
   harvested wood, the 100 year life of the carbon, market fees and log prices
   by state, and whether the project is still viable at 20 years. No written
   material yet.

A short closing chapter adds the errors into one total. Draws on chapter 18.

The author set the book's focus on 9 December 2026 as these margins for error,
in the words "That's the margins for error that we want the book to focus on".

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
