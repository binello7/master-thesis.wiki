# FullSWOF_2D: issues list

## Questions
* What is the parameter soil thickness? I modified it but had no effect on the
  simulation results
* What happens in "ChannelMiddleWeir" experiment? why does water disappear from
  the simulation through the boundary of imposed inflow?

## Bugs
* What happens with parameters *Kccoef* and *Kscoef*? Apparently *Kscoef* gets
  set to same value as *Kscoef*, although differently specified -> is the 
  simulator really using a double-layer soil?

## Modifications
* *huz_evolution* files are too heavy -> remove unnecessary printed information
  -> avoid reprinting topography for every saved time
* Outputs folders should be created automatically by FullSWOF. (Outputs +
  suffix). Why isn't it doing this? cross-platform issues? 
  (http://en.cppreference.com/w/cpp/experimental/fs/create_directory )

## Further development