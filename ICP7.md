# Creating a tree of universities in USA which can be zoomable, collapsable and can perform drag-drop
![](https://github.com/PavankumarManchala/CS5590_TEAM_12_ICP/blob/master/ICP7/documentation/home.png)
### 1. Zoomable
![](https://github.com/PavankumarManchala/CS5590_TEAM_12_ICP/blob/master/ICP7/documentation/zoom.png)

### 2. Collapse and expand
    The collapse and expand are performed on nodes, the main logic is based on presence of children and parent to the node.
function collapse(d) {
        if (d.children) {
            d._children = d.children;
            d._children.forEach(collapse);
            d.children = null;
        }
    }

    function expand(d) {
        if (d._children) {
            d.children = d._children;
            d.children.forEach(expand);
            d._children = null;
        }
    }
The output is shown below
![](https://github.com/PavankumarManchala/CS5590_TEAM_12_ICP/blob/master/ICP7/documentation/collapse1.png)

![](https://github.com/PavankumarManchala/CS5590_TEAM_12_ICP/blob/master/ICP7/documentation/collapse2.png)

3. Drag-drop
   To create this initialize function initiateDrag and pass parameters from parent node to target node.

    function initiateDrag(d, domNode) {
        draggingNode = d;
        d3.select(domNode).select('.ghostCircle').attr('pointer-events', 'none');
        d3.selectAll('.ghostCircle').attr('class', 'ghostCircle show');
        d3.select(domNode).attr('class', 'node activeDrag');

        svgGroup.selectAll("g.node").sort(function(a, b) { // select the parent and sort the path's
            if (a.id != draggingNode.id) return 1; // a is not the hovered element, send "a" to the back
            else return -1; // a is the hovered element, bring "a" to the front
        });
        // if nodes has children, remove the links and nodes
        if (nodes.length > 1) {
            // remove link paths
            links = tree.links(nodes);
            nodePaths = svgGroup.selectAll("path.link")
                .data(links, function(d) {
                    return d.target.id;
                }).remove();
![](https://github.com/PavankumarManchala/CS5590_TEAM_12_ICP/blob/master/ICP7/documentation/dragdrop2.png)
The ghost circle will be activated when we drag the node to target node. It gets terminated when we stop dragging.
![](https://github.com/PavankumarManchala/CS5590_TEAM_12_ICP/blob/master/ICP7/documentation/dragdrop1.png)
