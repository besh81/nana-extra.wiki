# nana::propertygrid

### <a href="https://besh81.github.io/nana-extra/propertygrid/propertygrid.html" target="_blank">Read documentation</a>
#### <a href="https://github.com/besh81/nana-extra/blob/master/propertygrid/demo/main.cpp" target="_blank">Check demo.cpp</a>

## Usage

	// include the header
	#include "propertygrid.h"
	#include "pgitems.h"
	...
	// declare the control
	nana::propertygrid propgrid;
	...
	// use the control
	auto cat = propgrid.append("category name"); // append category
	cat.append(nana::propertygrid::pgitem_ptr(new nana::pg_string_uint("label1", "100"))); // append unsigned int property
	cat.append(nana::propertygrid::pgitem_ptr(new nana::pg_color("color1", "255,0,0"))); // append color property
	...
	// connect the events
	propgrid.events().property_changed([](const nana::arg_propertygrid& arg)
	{
		...
	});

<img src="https://github.com/besh81/nana-extra/blob/master/screenshots/propertygrid.png" alt="propertygrid" height="450">
