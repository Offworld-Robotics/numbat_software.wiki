We need a processor for the robot and @mwoo769 mentioned that embedded / single board computers would be a good choice since they are cheap and we can network them together if we need more processing power.
<p>
We can test this out on some borrowed Sabre Lite boards. We should benchmark the setup (individual boards + boards networked together) to check it would meet our requirements with some off the shelf ROS modules (such as ones running hector-slam and vision processing). If it turns out it works nicely the boards cost $200 from element 14 (http://au.element14.com/jsp/search/productdetail.jsp?sku=2124398&COM=knode-sabre-space). If the sabre lite turns out to be overkill / not powerful enough we can look for other options
</p><p>
Link to spec sheet: http://www.farnell.com/datasheets/1753979.pdf
</p>