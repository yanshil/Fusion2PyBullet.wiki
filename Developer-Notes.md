* 03/25/2020 Support nested-component exportation!
* 03/27/2020: Error 2 solution

## TODO
* Need an elegant way to handle errors
* A support script to help with finding wrong joints

## Error 2 solution
![](https://github.com/yanshil/Fusion2Pyblluet/blob/master/imgs/Error2.PNG)
Get hint from https://forums.autodesk.com/t5/fusion-360-design-validate/errors-in-paste-new-component/td-p/8627582

It is something caused by trying to copy-paste a rigid body with captured history (i.e. scratches, other components, e.t.c)
Solution: 
1. Set "Do not Capture Design History" before running the script.
2. (In script) `design.designType = adsk.fusion.DesignTypes.DirectDesignType`

