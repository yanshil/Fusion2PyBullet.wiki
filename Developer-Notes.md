* 03/31/2020: Fix the missing exportation in Joint2Graphviz
* 03/27/2020: Error 2 fixed (In fact looks like Error 1 is also solved when Joint2Graphviz test is passed)
* 03/25/2020 Support nested-component exportation!


## Error 2 solution
![](https://github.com/yanshil/Fusion2Pyblluet/blob/master/imgs/Error2.PNG)
Get hint from https://forums.autodesk.com/t5/fusion-360-design-validate/errors-in-paste-new-component/td-p/8627582

It is something caused by trying to copy-paste a rigid body with captured history (i.e. scratches, other components, e.t.c)
Solution: 
1. Set "Do not Capture Design History" before running the script.
2. (In script) `design.designType = adsk.fusion.DesignTypes.DirectDesignType`

