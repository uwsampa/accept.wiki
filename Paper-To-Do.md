### Big Additions

- [x] Intro rework. See [the other to-do page](ASPLOS-To-Do). @sampsyo @luisceze
  - [x] Ensure we sell ACCEPT's advantages over manual transformation (from PLDI reviews). Probably mention relative broadness of our "deployment" (i.e., undergrads have successfully used this). @sampsyo
- [x] Region selection in Section 4.2. @andreolb 
- [x] Neural network "optimization" description in 4.3. @andreolb @tmoreau89 
- [x] NPU implementation details in 6.2. @tmoreau89 
- [x] Annotation section should emphasize that escape hatches are unsound and intentionally so (something that made PLDI reviewers angry). This is a practical system dealing with imperfect realities. Maybe also place more emphasis training/testing divide to build confidence in results. @sampsyo
- [ ] Perspectives from undergrads in eval.

### Details

- [x] New title? We currently have "software" but the NPU thing is pretty hardwarey. It would also be nice to emphasize the new "practical" part of the motivation: something you can use today.
- [x] Lots of cuts in 6.2 and 6.3 (too many irrelevant implementation details). @sampsyo
- [x] Experimental setup details for Zynq in 7.2.
- [x] Cut AA relaxation stuff.

### Results

- [x] Add NPU results.
- [x] Add Wisp results.
- [x] Collect a new batch of x86 results?
- [x] Add some sort of quantification of the annotation burden?
- [ ] Similarly, some sort of quantification of the value of auto-tuning? How many configurations were explored, and how hard was it to find a good one? Would an exhaustive search find anything better (we could do an exhaustive search for one benchmark as a case study)?
- [ ] Time allowing: re-introduce and measure "nullify" optimization?
- [ ] Error bars in the figure, and possibly statistical tests to show speedup.