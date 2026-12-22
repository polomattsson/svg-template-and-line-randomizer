# SVG Template and Line Randomizer
For creating SVG geometric lines, drawings, symbols, logos and icons. Explore creative possibilities of template combinations.

I made this app with the basic idea of wanting to know how many designs could be discovered from drawing simple lines across a circle. Its a little rough around the edges but gets the job done. This app can go in many directions. Right now its very instant and to the point with just creating lines. But it could be turned into a really nice design app with user collections, scoreboards and a creative community rallying around new art.

## Overview
- Shuffle active paths instantly to find new ways lines comes together
- Slider feature to control amount of paths to randomly shuffle between
- Click/tap feature to show/hide paths
- Mirror axis slider for symmetry in 180, 120, 90 and 60 degrees.
- Export SVG file downloads
- Made with HTML/CSS/JS/SVG as a web app for desktop and mobile

## How to use
- Choose any geometry template.
- Adjust amount of lines with the slider. Use a low number like 5-10.
- Click Keep to save all lines as a new group.
- Choose another template or combine many – to continue creating.
- Repeat to build your unique composition.
- Click Export to download your SVG art.

## Notice / Caution
- Sometimes a click wont add or remove a line. You can always edit it later using a SVG editor after export.
- Slider/Reshuffle/Clear only affect current working paths and not layers.
- Changing color theme undos all changes made with a tap/click.

## Example output
### Completed drawings made with the app
<picture>
 <img alt="completed drawings" src="https://github.com/polomattsson/svg-template-and-line-randomizer/blob/f937ff6df86a99c396e8218dd1e3716ada7dea9e/completed-drawings.png">
</picture>

### Colored shapes (feature coming soon)

<picture>
 <img alt="completed drawings" src="https://github.com/polomattsson/svg-template-and-line-randomizer/blob/9d4d196f48f7557c78f34cdb4b54edd6623337e0/colored-shapes.png">
</picture>

## List of currently available templates
- Large Circle
- Medium Circle
- Small Circle
- 7 Circles
- 7 Circles 173 Radius
- Radial Spokes
- Radial Spokes Compact
- Yin Yang
- Seed of Life (Overlapping Intersect)
- Nested Target (Concentric)

## Further development
### Creating a template with a javascript helper function
``` 
        /**
         * Break a complete circle down into 6 distinct arc segments
         */
        function drawSubdividedCircle(cx, cy, r, baseRotation) {
            for (let i = 0; i < CONFIG.ARC_SEGMENTS; i++) {
                const startAngle = baseRotation + (i * Math.PI) / 3;
                const endAngle = baseRotation + ((i + 1) * Math.PI) / 3;
                	drawArcSegment(cx, cy, r, startAngle, endAngle);
            }
        }
``` 
Then add your template in function generateGeometry.
``` 
            if (type === 'mediumCircle') {
                const distance = r * 2;
                const distance2 = r * 2 + 73.23 * 2;
			drawSubdividedCircle(cx, cy, r +100, ro +0);
            }
```
And finally in HTML.
```
    <div class="app-wrapper">
    <!-- Control Panel -->
    <div class="controls">
        <!-- Template Selection Menu -->
        <div class="control-group template-dropdown is-hidden">
            <label for="templateSelect">Template</label>
            <select id="templateSelect" aria-label="Select geometry template">
                <option value="mediumCircle">Medium Circle</option>
            </select>
        </div>
```
### Other
- Creating shapes from paths
- Coloring shapes
- Ready to use color themes and groups
- Improved user interface for desktop and mobile
- Template extension for easy adding of more and custom templates.
