## Introduction
In order to better view the subtle differences between different coordinate changes, it can be helpful to overlay two plots of the type shown in [[Documentation and Examples for illustrate_backbone_shapespace]].

## Result
![IMG: Constant Curvature Example](images/BackboneExamples/overlayEx.png)

## Full Code
```matlab
% Create plots in separate figures.
[x,y] = ndgrid([-6,-3,0,3,6]);
snakeshape = {@serpenoid_1;@serpenoid_2};
illustrate_backbone_shapespace(snakeshape,{x;y},'com-mean',1)
illustrate_backbone_shapespace(snakeshape,{x;y},'serpenoid_lowRe',2)

% Move the child axes into a single figure.
ax = get(gcf,'Children');
figure(1)
set(ax,'Parent',gcf)
close(2) % Close the now empty figure.
axes = get(gcf,'Children');

% Make top axis transparent
axes(1).Visible = 'off';

% Fix axis limits
XMax = max(axes(1).XLim(2), axes(2).XLim(2));
XMin = min(axes(1).XLim(1), axes(2).XLim(1));
axes(1).XLim = [XMin XMax];
axes(2).XLim = [XMin XMax];
YMax = max(axes(1).YLim(2), axes(2).YLim(2));
YMin = min(axes(1).YLim(1), axes(2).YLim(1));
axes(1).YLim = [YMin YMax];
axes(2).YLim = [YMin YMax];

% Change colors to differentiate snakes
for i = 1:size(axes(1).Children,1)
	axes(1).Children(i).Color=[0 0 0];
	axes(2).Children(i).Color=[1 0 0];
end
```

## Requirements to Run
- Within ``UserFiles/[your user folder]/sysplotter_data``, you must have a file called ``sysf_serpenoid_lowRe_calc.mat``.
	- If this is not present, open SysPlotter and run the system *Viscous swimmer: Serpenoid* to generate this calc file.
- If you recieve an error like ``Undefined function or variable 'illustrate_backbone_shapespace'.``, try running SysPlotter in order to fix your MATLAB path.