# How to Edit Templates on line

http://freemarker-online.kenshoo.com/

There is a web site that can be used to help create and validate templates that are used with XStreamer.   Since XStreamer makes use of the XWS Spec you can output any squad in this format and setup the data model for the Online Freemarker Editor as below.

The program is pretty basic but it does give a way to evaluate and help create your templates.

## Sample Template

```
<html>
<head>
  <style>
    body { margin: 5px;
           color: #F8F8FF;
           text-shadow: 4px 1px #000000;
           text-align: right;
         }

    .squad { padding:5px;
             background-image: linear-gradient(rgba(0, 0, 0, 0.5),rgba(0, 0, 0, 0.5)); 
         }
    .pilot { font-size: 14pt; margin-botton: 2px;}
    .shields { font-size: 14pt; color: cyan; }
    .hull { font-size: 14pt; color: yellow; }
  </style>
</head>
<body>
<#list xwsspec.pilots as pilot>
<div class="squad">
<b class="pilot">${pilot.name} (${pilot.points})</b><br/>
<b class="shields">${(pilot.shields)!"0"}</b> <image style="vertical-align: middle;" height="30" width="30" src="images/Token_Shield.png"/>&nbsp;&nbsp;
<b class="hull">${(pilot.hull)!"0"}</b><image style="vertical-align: middle;" height="30" width="30"src="images/Token_Hull.png"/>
<br/>
</div>
</#list>

</body>
</html>
```

## Sample Data Model
```

xwsspec = {"description":"","faction":"rebel","name":"Close Proximity","pilots":[{"name":"goldsquadronpilot","points":24,"ship":"ywing","upgrades":{"turret":["ioncannonturret"],"amd":["r2astromech"]}},{"name":"goldsquadronpilot","points":24,"ship":"ywing", "shields":"0", "hull":"0","upgrades":{"turret":["ioncannonturret"],"amd":["r2astromech"]}},{"name":"goldsquadronpilot","points":26,"ship":"ywing", "shields":"0", "hull":"0", "upgrades":{"turret":["autoblasterturret"],"torpedo":["extramunitions","bombloadout"],"amd":["r2astromech"],"bomb":["proximitymines"]}},{"name":"goldsquadronpilot","points":26,"ship":"ywing", "shields":"0", "hull":"0","upgrades":{"turret":["autoblasterturret"],"torpedo":["extramunitions","bombloadout"],"amd":["r2astromech"],"bomb":["proximitymines"]}}],"points":100,"vendor":{"yasb":{"builder":"(Yet Another) X-Wing Miniatures Squad Builder","builder_url":"https://geordanr.github.io/xwing/","link":"https://geordanr.github.io/xwing/?f=Rebel%20Alliance&d=v4!s!9:0,-1,-1,2:-1:-1:;9:0,-1,-1,2:-1:-1:;9:120,126,116,2:-1:-1:U.28;9:120,126,116,2:-1:-1:U.28&sn=Close%20Proximity"}},"version":"0.3.0"}

```

You can export the data from the xwing-data project as well, and set some example