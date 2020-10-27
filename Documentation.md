## Scene panel

<!-- I had to use html for readibility and table organization -->
<table>
    <tr>
        <th>Overview</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>
            <img src="img/refresh-btn.png" alt="refresh button">
        </td>
        <td>
            <ul>
                <li><strong>Refresh</strong>: recompute calculation (not automatic due to performance reasons). Tells you the time of the last refresh.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>
            <img src="img/fast-options.png" alt="fast options">
        </td>
        <td>
            <ul>
                <li><strong>Only selected</strong>: allow toggle computation between all meshes in active View Layers or only meshes in current selection</li>
                <li><strong>Options</strong>: show/hide more options</li>
                <li><strong>Select nGons objects</strong>: select only objects with nGons</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>
            <img src="img/stats.png" alt="stats">
        </td>
        <td>
            <ul>
                <li>clicking on columns name toggle/change meshes sorting</li>
                <li><code>*</code> char on Verts column tell you if if the mesh is out of the 16b mesh vertex buffer limit (<a href="https://en.wikipedia.org/wiki/65,535#In_computing" rel="nofollow">65 535</a>)</li>
                <li><code>±</code> char on Tris column tell you if nGons are in the place</li>
                <li><code>k</code> is for thousands</li>
                <li>Area is shown as m²</li>
                <li>Vertex count take into account smooth and sharp edges (however objects have to be in Shade Smooth)</li>
            </ul>
        </td>
    </tr>
</table>

## Preferences

![preferences](img/preferences.png)

- **Show only**: allow to enable/disable a column
- **Trim large numbers**: if a number is bigger than 1000, replace thousands by `k` symbol