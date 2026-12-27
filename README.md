# Swimming pool discharge pipe design

How wide does a drain pipe have to be to empty a swimming pool in under four hours, using gravity alone? This was our ME 311 (Fluid Mechanics) group design project at KFUPM.

![Sketch of the pool and its discharge pipe](images/pool-setup.png)

## The answer

On paper, a 2.5 in pipe empties a 1 m deep pool in 3.2 hours. That assumes water slides through the pipe without friction. Once friction is included, the same pipe takes 8.35 hours, more than twice the limit.

![Drain time for each pipe size compared with the 4 hour limit](images/drain-time.png)

We recommended a 3.5 in or 4 in smooth PVC pipe, which drains the pool in 3.61 or 2.62 hours with friction included.

## How we got there

1. We derived the drain time from Bernoulli's equation and conservation of mass.
2. An Excel model compared 12 combinations: three water depths (1, 2 and 3 m) and four pipe sizes (1.5, 2, 2.5 and 3 in). Four met the limit without friction, and the 1 m pool with a 2.5 in pipe was the cheapest of them.
3. We added pipe friction and entrance losses. They use up about 82% of the available water pressure and cut the starting flow from 14.03 to 5.96 L/s.

![Flow rate with and without friction](images/ideal-vs-real-flow.png)

The frictionless drain time, for pool area $A_p$, starting depth $H$ and pipe diameter $D$:

$$t_d = \frac{8 A_p \sqrt{H}}{\pi D^2 \sqrt{2g}}$$

## My part

I built the Excel model, the flow graphs and the drain time comparison, and worked on the pipe selection and the frictionless results.

## Files

- [Full report (PDF)](report/pool-discharge-pipe-design-report-anonymized.pdf), also as [Word](report/pool-discharge-pipe-design-report-anonymized.docx)
- [Calculation workbook (Excel)](calculations/pool-drainage-calculations.xlsx), covering the frictionless cases

This is coursework and has not been tested on a real pool. My teammates' names and IDs have been removed.
