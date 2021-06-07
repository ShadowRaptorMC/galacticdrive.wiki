`<!DOCTYPE html>
<html><!--–– Celestial Object Viewer v0.2.5––--><!--–– Written by Daniel Comstock 04/19/2020 ––--><head>
<meta http-equiv="content-type" content="text/html; charset=UTF-8"></head><body>
 
 
        <label for="xml_paste">celestialObjects.xml: </label>
        <input type="text" id="xml_paste_field" placeholder="paste here" value="&lt;?xml version=&quot;1.0&quot; encoding=&quot;utf-8&quot;?&gt; &lt;worldGeneration version=&quot;3&quot; 				 xmlns=&quot;http://warpdrive.lemadec.org&quot; 				 xmlns:xsi=&quot;http://www.w3.org/2001/XMLSchema-instance&quot; 				 xsi:schemaLocation=&quot;http://warpdrive.lemadec.org WarpDrive.xsd&quot;&gt; 	 	&lt;celestialObject id=&quot;Hyperspace&quot;&gt; 		&lt;size x=&quot;200000&quot; z=&quot;200000&quot; /&gt; 		&lt;name&gt;Hyperspace&lt;/name&gt; 		&lt;description&gt;Your ship warp bubble is your\nonly protection.&lt;/description&gt; 		 		&lt;dimension id=&quot;-100&quot; isBreathable=&quot;false&quot; isHyperspace=&quot;true&quot; gravity=&quot;legacyHyperspace&quot;&gt; 			&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 			&lt;provider type=&quot;WarpDriveHyperspace&quot; /&gt; 		&lt;/dimension&gt; 		 		&lt;skybox&gt; 			&lt;backgroundColor red=&quot;1.0&quot; green=&quot;0.0&quot; blue=&quot;0.0&quot; /&gt; 			&lt;starBrightnessBase&gt;0.2&lt;/starBrightnessBase&gt; 			&lt;starBrightnessVanilla&gt;0.0&lt;/starBrightnessVanilla&gt; 			&lt;celestialObjectOpacity&gt;0.3&lt;/celestialObjectOpacity&gt; 			&lt;fogColor red=&quot;0.15&quot; green=&quot;0.0&quot; blue=&quot;0.0&quot; /&gt; 			&lt;fogFactor red=&quot;0.0&quot; green=&quot;0.0&quot; blue=&quot;0.0&quot; /&gt; 		&lt;/skybox&gt; 		 		&lt;celestialObject id=&quot;solarSystem&quot;&gt; 			&lt;parent&gt; 				&lt;center x=&quot;-30000&quot; z=&quot;-30000&quot; /&gt; 			&lt;/parent&gt; 			&lt;size x=&quot;100000&quot; z=&quot;100000&quot; /&gt; 			&lt;name&gt;Space&lt;/name&gt; 			&lt;description&gt;The safest place to be, at least from parasites. Filled with §6resources§r.&lt;/description&gt; 			&lt;dimension id=&quot;-101&quot; isBreathable=&quot;false&quot; gravity=&quot;legacySpace&quot;&gt; 				&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 				&lt;provider type=&quot;WarpDriveSpace&quot; /&gt; 				&lt;generate group=&quot;moon&quot; ratio=&quot;0.00076&quot; /&gt; 				&lt;generate group=&quot;asteroid&quot; ratio=&quot;0.00340&quot; /&gt; 				&lt;generate group=&quot;asteroids_field&quot; ratio=&quot;0.00080&quot; /&gt; 			&lt;/dimension&gt; 			 			&lt;skybox&gt; 				&lt;backgroundColor red=&quot;0.0&quot; green=&quot;0.0&quot; blue=&quot;0.0&quot; /&gt; 				&lt;starBrightnessBase&gt;0.9&lt;/starBrightnessBase&gt; 				&lt;starBrightnessVanilla&gt;0.0&lt;/starBrightnessVanilla&gt; 				&lt;celestialObjectOpacity&gt;1.0&lt;/celestialObjectOpacity&gt; 				&lt;fogColor red=&quot;0.0&quot; green=&quot;0.0&quot; blue=&quot;0.0&quot; /&gt; 				&lt;fogFactor red=&quot;0.0&quot; green=&quot;0.0&quot; blue=&quot;0.0&quot; /&gt; 			&lt;/skybox&gt; 			 			&lt;celestialObject id=&quot;solar-sun&quot;&gt; 				&lt;parent&gt; 					&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 				&lt;/parent&gt; 				&lt;size x=&quot;20000&quot; z=&quot;20000&quot; /&gt; 				&lt;render red=&quot;0.80&quot; green=&quot;0.50&quot; blue=&quot;0.20&quot; alpha=&quot;1.00&quot; texture=&quot;&quot; /&gt; 				&lt;render red=&quot;0.80&quot; green=&quot;0.70&quot; blue=&quot;0.30&quot; alpha=&quot;0.40&quot; texture=&quot;warpdrive:textures/celestial/surface_icy2.png&quot; periodU=&quot;-20&quot; periodV=&quot;104&quot; additive=&quot;true&quot; /&gt; 				&lt;render red=&quot;0.80&quot; green=&quot;0.55&quot; blue=&quot;0.10&quot; alpha=&quot;0.48&quot; texture=&quot;warpdrive:textures/celestial/surface_metallic1.png&quot; periodU=&quot;-40&quot; periodV=&quot;140&quot; additive=&quot;true&quot; /&gt; 				&lt;render red=&quot;0.80&quot; green=&quot;0.45&quot; blue=&quot;0.30&quot; alpha=&quot;0.34&quot; texture=&quot;warpdrive:textures/celestial/surface_magma1.png&quot; periodU=&quot;24&quot; periodV=&quot;-35&quot; additive=&quot;true&quot; /&gt; 				&lt;render red=&quot;0.80&quot; green=&quot;0.50&quot; blue=&quot;0.20&quot; alpha=&quot;0.08&quot; texture=&quot;&quot; /&gt; 				&lt;render red=&quot;0.75&quot; green=&quot;0.48&quot; blue=&quot;0.20&quot; alpha=&quot;0.08&quot; texture=&quot;&quot; /&gt; 				&lt;render red=&quot;0.70&quot; green=&quot;0.55&quot; blue=&quot;0.20&quot; alpha=&quot;0.08&quot; texture=&quot;&quot; /&gt; 			&lt;/celestialObject&gt; 			 			&lt;celestialObject id=&quot;solar-mercury&quot;&gt; 				&lt;parent&gt; 					&lt;center x=&quot;13000&quot; z=&quot;-11000&quot; /&gt; 				&lt;/parent&gt; 				&lt;size x=&quot;4000&quot; z=&quot;4000&quot; /&gt; 				&lt;name&gt;Mercury&lt;/name&gt; 				&lt;description&gt;Still a bit cold... not.&lt;/description&gt; 				&lt;dimension id=&quot;-1&quot; isBreathable=&quot;true&quot; gravity=&quot;normal&quot;&gt; 					&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 				&lt;/dimension&gt; 				--&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;1.00&quot; blue=&quot;1.00&quot; alpha=&quot;1.00&quot; texture=&quot;warpdrive:textures/celestial/surface_magma1.png&quot; periodU=&quot;-1247&quot; periodV=&quot;-807&quot; /&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;1.00&quot; blue=&quot;0.60&quot; alpha=&quot;0.20&quot; texture=&quot;minecraft:textures/blocks/netherrack.png&quot; periodU=&quot;-21500&quot; /&gt; 				&lt;render red=&quot;0.60&quot; green=&quot;0.55&quot; blue=&quot;0.20&quot; alpha=&quot;0.05&quot; texture=&quot;warpdrive:textures/celestial/cloud_small2.png&quot; periodU=&quot;100&quot; periodV=&quot;600&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;0.50&quot; blue=&quot;0.50&quot; alpha=&quot;0.12&quot; /&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;0.50&quot; blue=&quot;0.50&quot; alpha=&quot;0.11&quot; /&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;0.50&quot; blue=&quot;0.50&quot; alpha=&quot;0.10&quot; /&gt; 			&lt;/celestialObject&gt; 			 			&lt;celestialObject id=&quot;solar-venus&quot;&gt; 				&lt;parent&gt; 					&lt;center x=&quot;-20000&quot; z=&quot;-18000&quot; /&gt; 				&lt;/parent&gt; 				&lt;size x=&quot;4000&quot; z=&quot;4000&quot; /&gt; 				&lt;name&gt;Venus&lt;/name&gt; 				&lt;description&gt;Humans made a mistake using this planet as their nuclear waste depot...&lt;/description&gt; 				&lt;dimension id=&quot;4598&quot; isBreathable=&quot;true&quot; gravity=&quot;normal&quot;&gt; 					&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 				&lt;/dimension&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;1.00&quot; blue=&quot;1.00&quot; alpha=&quot;1.00&quot; texture=&quot;nuclearcraft:textures/blocks/dry_earth.png&quot; periodU=&quot;8000&quot; periodV=&quot;1400&quot; /&gt; 				&lt;render red=&quot;0.10&quot; green=&quot;1.00&quot; blue=&quot;0.80&quot; alpha=&quot;0.10&quot; texture=&quot;minecraft:textures/blocks/glowstone.png&quot; periodU=&quot;24500&quot; /&gt; 				&lt;render red=&quot;0.30&quot; green=&quot;0.95&quot; blue=&quot;0.20&quot; alpha=&quot;0.15&quot; texture=&quot;warpdrive:textures/celestial/cloud_small1.png&quot; periodU=&quot;100&quot; periodV=&quot;1100&quot; additive=&quot;true&quot; /&gt; 				&lt;render red=&quot;0.60&quot; green=&quot;0.80&quot; blue=&quot;0.50&quot; alpha=&quot;0.12&quot; /&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;0.80&quot; blue=&quot;0.50&quot; alpha=&quot;0.11&quot; /&gt; 				&lt;render red=&quot;0.50&quot; green=&quot;0.80&quot; blue=&quot;0.50&quot; alpha=&quot;0.10&quot; /&gt; 			&lt;/celestialObject&gt; 			 			&lt;celestialObject id=&quot;space1-moon&quot;&gt; 				&lt;parent&gt; 					&lt;center x=&quot;-28000&quot; z=&quot;35000&quot; /&gt; 				&lt;/parent&gt; 				&lt;size x=&quot;4000&quot; z=&quot;4000&quot; /&gt; 				&lt;name&gt;The Moon&lt;/name&gt; 				&lt;description&gt;It was nice after the terraforming... until it blew up and became even better!&lt;/description&gt; 				&lt;dimension id=&quot;130&quot; isBreathable=&quot;true&quot; gravity=&quot;normal&quot;&gt; 					&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 				&lt;/dimension&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;1.00&quot; blue=&quot;0.50&quot; alpha=&quot;1.00&quot; texture=&quot;warpdrive:textures/celestial/surface_island2.png&quot; /&gt; 				&lt;render red=&quot;0.50&quot; green=&quot;1.00&quot; blue=&quot;0.50&quot; alpha=&quot;0.30&quot; texture=&quot;warpdrive:textures/celestial/surface_desert1.png&quot; periodU=&quot;21500&quot; /&gt; 				&lt;render red=&quot;0.30&quot; green=&quot;0.40&quot; blue=&quot;0.50&quot; alpha=&quot;0.12&quot; /&gt; 				&lt;render red=&quot;0.30&quot; green=&quot;0.40&quot; blue=&quot;0.50&quot; alpha=&quot;0.11&quot; /&gt; 				&lt;render red=&quot;0.30&quot; green=&quot;0.40&quot; blue=&quot;0.50&quot; alpha=&quot;0.10&quot; /&gt; 			&lt;/celestialObject&gt; 			 			&lt;celestialObject id=&quot;solar-earth&quot;&gt; 				&lt;parent&gt; 					&lt;center x=&quot;-35000&quot; z=&quot;35000&quot; /&gt; 				&lt;/parent&gt; 				&lt;size x=&quot;10000&quot; z=&quot;10000&quot; /&gt; 				&lt;name&gt;Undead Earth&lt;/name&gt; 				&lt;description&gt;The age of the zombie will never pass!&lt;/description&gt; 				&lt;dimension id=&quot;0&quot; isBreathable=&quot;true&quot; gravity=&quot;normal&quot;&gt; 					&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 				&lt;/dimension&gt; 				&lt;render red=&quot;0.70&quot; green=&quot;0.70&quot; blue=&quot;0.70&quot; alpha=&quot;1.00&quot; texture=&quot;warpdrive:textures/celestial/surface_temperate2.png&quot; periodU=&quot;8000&quot; periodV=&quot;1400&quot; /&gt; 				&lt;render red=&quot;0.70&quot; green=&quot;0.70&quot; blue=&quot;0.70&quot; alpha=&quot;0.50&quot; texture=&quot;warpdrive:textures/celestial/surface_island1.png&quot; periodV=&quot;1400&quot; additive=&quot;true&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;0.95&quot; blue=&quot;1.00&quot; alpha=&quot;0.15&quot; texture=&quot;warpdrive:textures/celestial/cloud_small1.png&quot; periodU=&quot;100&quot; periodV=&quot;1100&quot; additive=&quot;true&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;0.90&quot; blue=&quot;1.00&quot; alpha=&quot;0.15&quot; texture=&quot;warpdrive:textures/celestial/cloud_medium1.png&quot; periodU=&quot;300&quot; periodV=&quot;1500&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.80&quot; green=&quot;0.70&quot; blue=&quot;1.00&quot; alpha=&quot;0.15&quot; texture=&quot;warpdrive:textures/celestial/cloud_large1.png&quot; periodU=&quot;500&quot; periodV=&quot;2100&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.50&quot; green=&quot;0.50&quot; blue=&quot;1.00&quot; alpha=&quot;0.08&quot; /&gt; 				&lt;render red=&quot;0.50&quot; green=&quot;0.50&quot; blue=&quot;1.00&quot; alpha=&quot;0.08&quot; /&gt; 				&lt;render red=&quot;0.50&quot; green=&quot;0.50&quot; blue=&quot;1.00&quot; alpha=&quot;0.08&quot; /&gt; 			&lt;/celestialObject&gt; 			 			&lt;celestialObject id=&quot;solar-tropics&quot;&gt; 				&lt;parent&gt; 					&lt;center x=&quot;10000&quot; z=&quot;35000&quot; /&gt; 				&lt;/parent&gt; 				&lt;size x=&quot;6000&quot; z=&quot;6000&quot; /&gt; 				&lt;name&gt;Tropics&lt;/name&gt; 				&lt;description&gt;Not the vacation you were expecting.&lt;/description&gt; 				&lt;dimension id=&quot;-127&quot; isBreathable=&quot;true&quot; gravity=&quot;normal&quot;&gt; 					&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 				&lt;/dimension&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;1.00&quot; blue=&quot;1.00&quot; alpha=&quot;1.00&quot; texture=&quot;warpdrive:textures/celestial/surface_temperate1.png&quot; periodU=&quot;8000&quot; periodV=&quot;1400&quot; /&gt; 				&lt;render red=&quot;0.00&quot; green=&quot;0.95&quot; blue=&quot;1.00&quot; alpha=&quot;0.25&quot; texture=&quot;warpdrive:textures/celestial/surface_magma1.png&quot; periodU=&quot;-168&quot; periodV=&quot;-1550&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;0.90&quot; blue=&quot;1.00&quot; alpha=&quot;0.25&quot; texture=&quot;warpdrive:textures/celestial/cloud_large1.png&quot; periodU=&quot;172&quot; periodV=&quot;1710&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;0.90&quot; blue=&quot;1.00&quot; alpha=&quot;0.15&quot; texture=&quot;warpdrive:textures/celestial/cloud_medium2.png&quot; periodU=&quot;300&quot; periodV=&quot;1500&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;0.90&quot; blue=&quot;1.00&quot; alpha=&quot;0.09&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;0.90&quot; blue=&quot;1.00&quot; alpha=&quot;0.08&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;0.90&quot; blue=&quot;1.00&quot; alpha=&quot;0.08&quot; /&gt; 			&lt;/celestialObject&gt; 			 			&lt;celestialObject id=&quot;solar-atum&quot;&gt; 				&lt;parent&gt; 					&lt;center x=&quot;33500&quot; z=&quot;14000&quot; /&gt; 				&lt;/parent&gt; 				&lt;size x=&quot;7000&quot; z=&quot;7000&quot; /&gt; 				&lt;name&gt;Atum&lt;/name&gt; 				&lt;description&gt;Space-Camel un-paradise.&lt;/description&gt; 				&lt;dimension id=&quot;17&quot; isBreathable=&quot;true&quot; gravity=&quot;normal&quot;&gt; 					&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 				&lt;/dimension&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;1.00&quot; blue=&quot;0.60&quot; alpha=&quot;1.00&quot; texture=&quot;warpdrive:textures/celestial/surface_desert2.png&quot; periodU=&quot;8000&quot; periodV=&quot;1400&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;1.00&quot; blue=&quot;0.60&quot; alpha=&quot;0.40&quot; texture=&quot;atum:textures/blocks/sand.png&quot; periodV=&quot;1400&quot; /&gt; 				&lt;render red=&quot;0.80&quot; green=&quot;0.50&quot; blue=&quot;0.60&quot; alpha=&quot;0.30&quot; texture=&quot;warpdrive:textures/celestial/surface_rock3.png&quot; periodV=&quot;1400&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;0.95&quot; blue=&quot;0.60&quot; alpha=&quot;0.15&quot; texture=&quot;warpdrive:textures/celestial/cloud_small1.png&quot; periodU=&quot;180&quot; periodV=&quot;1100&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;0.90&quot; blue=&quot;0.60&quot; alpha=&quot;0.15&quot; texture=&quot;warpdrive:textures/celestial/cloud_medium1.png&quot; periodU=&quot;312&quot; periodV=&quot;1500&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;0.90&quot; blue=&quot;0.60&quot; alpha=&quot;0.25&quot; texture=&quot;warpdrive:textures/celestial/cloud_large1.png&quot; periodU=&quot;172&quot; periodV=&quot;1710&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.40&quot; green=&quot;0.50&quot; blue=&quot;1.00&quot; alpha=&quot;0.09&quot; /&gt; 				&lt;render red=&quot;0.40&quot; green=&quot;0.50&quot; blue=&quot;0.60&quot; alpha=&quot;0.08&quot; /&gt; 				&lt;render red=&quot;0.40&quot; green=&quot;0.50&quot; blue=&quot;1.00&quot; alpha=&quot;0.08&quot; /&gt; 			&lt;/celestialObject&gt; 			 			&lt;celestialObject id=&quot;solar-betweenlands&quot;&gt; 				&lt;parent&gt; 					&lt;center x=&quot;3500&quot; z=&quot;-32500&quot; /&gt; 				&lt;/parent&gt; 				&lt;size x=&quot;4000&quot; z=&quot;4000&quot; /&gt; 				&lt;name&gt;BetweenLands&lt;/name&gt; 				&lt;description&gt;Something in the air keeps the parasites away, to say nothing of the local residents.&lt;/description&gt; 				&lt;dimension id=&quot;20&quot; isBreathable=&quot;false&quot; gravity=&quot;normal&quot;&gt; 					&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 				&lt;/dimension&gt; 				&lt;render red=&quot;0.60&quot; green=&quot;0.90&quot; blue=&quot;0.50&quot; alpha=&quot;1.00&quot; texture=&quot;warpdrive:textures/celestial/surface_temperate3.png&quot; periodU=&quot;8000&quot; periodV=&quot;1400&quot; /&gt; 				&lt;render red=&quot;0.60&quot; green=&quot;0.50&quot; blue=&quot;0.50&quot; alpha=&quot;0.30&quot; texture=&quot;warpdrive:textures/celestial/surface_metallic1.png&quot; periodV=&quot;1400&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.70&quot; green=&quot;0.95&quot; blue=&quot;0.50&quot; alpha=&quot;0.15&quot; texture=&quot;warpdrive:textures/celestial/cloud_small2.png&quot; periodU=&quot;-170&quot; periodV=&quot;1050&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.70&quot; green=&quot;0.90&quot; blue=&quot;0.80&quot; alpha=&quot;0.15&quot; texture=&quot;warpdrive:textures/celestial/cloud_medium2.png&quot; periodU=&quot;-172&quot; periodV=&quot;1510&quot; additive=&quot;true&quot; /&gt; 				&lt;render red=&quot;0.40&quot; green=&quot;0.70&quot; blue=&quot;0.50&quot; alpha=&quot;0.30&quot; /&gt; 				&lt;render red=&quot;0.40&quot; green=&quot;0.40&quot; blue=&quot;0.40&quot; alpha=&quot;0.10&quot; /&gt; 				&lt;render red=&quot;0.40&quot; green=&quot;0.30&quot; blue=&quot;0.70&quot; alpha=&quot;0.08&quot; /&gt; 			&lt;/celestialObject&gt;  			&lt;celestialObject id=&quot;solar-Glacia&quot;&gt; 				&lt;parent&gt; 					&lt;center x=&quot;36000&quot; z=&quot;-43000&quot; /&gt; 				&lt;/parent&gt; 				&lt;size x=&quot;5000&quot; z=&quot;5000&quot; /&gt; 				&lt;name&gt;Glacia&lt;/name&gt; 				&lt;description&gt;Once an economic powerhouse, but the stock market froze.&lt;/description&gt; 				&lt;dimension id=&quot;111&quot; isBreathable=&quot;true&quot; gravity=&quot;normal&quot;&gt; 					&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 				&lt;/dimension&gt; 				&lt;render red=&quot;0.00&quot; green=&quot;0.60&quot; blue=&quot;0.60&quot; alpha=&quot;1.00&quot; texture=&quot;warpdrive:textures/celestial/surface_oceanic2.png&quot; periodU=&quot;8000&quot; periodV=&quot;1400&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.80&quot; green=&quot;0.80&quot; blue=&quot;0.80&quot; alpha=&quot;0.70&quot; texture=&quot;warpdrive:textures/celestial/surface_icy1.png&quot; periodV=&quot;1400&quot; /&gt; 				&lt;render red=&quot;0.70&quot; green=&quot;0.95&quot; blue=&quot;0.50&quot; alpha=&quot;0.15&quot; texture=&quot;warpdrive:textures/celestial/cloud_small2.png&quot; periodU=&quot;-170&quot; periodV=&quot;1050&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.70&quot; green=&quot;0.90&quot; blue=&quot;0.80&quot; alpha=&quot;0.40&quot; texture=&quot;warpdrive:textures/celestial/cloud_medium2.png&quot; periodU=&quot;-172&quot; periodV=&quot;1510&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.40&quot; green=&quot;0.70&quot; blue=&quot;1.00&quot; alpha=&quot;0.09&quot; /&gt; 				&lt;render red=&quot;0.40&quot; green=&quot;0.60&quot; blue=&quot;1.00&quot; alpha=&quot;0.08&quot; /&gt; 				&lt;render red=&quot;0.40&quot; green=&quot;0.50&quot; blue=&quot;1.00&quot; alpha=&quot;0.08&quot; /&gt; 			&lt;/celestialObject&gt;  			&lt;celestialObject id=&quot;solar-Hilund&quot;&gt; 				&lt;parent&gt; 					&lt;center x=&quot;-24000&quot; z=&quot;8500&quot; /&gt; 				&lt;/parent&gt; 				&lt;size x=&quot;3500&quot; z=&quot;3500&quot; /&gt; 				&lt;name&gt;Hilund&lt;/name&gt; 				&lt;description&gt;Evidence of nuclear destruction everywhere...&lt;/description&gt; 				&lt;dimension id=&quot;112&quot; isBreathable=&quot;true&quot; gravity=&quot;normal&quot;&gt; 					&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 				&lt;/dimension&gt; 				&lt;render red=&quot;0.70&quot; green=&quot;0.80&quot; blue=&quot;0.50&quot; alpha=&quot;1.00&quot; texture=&quot;warpdrive:textures/celestial/surface_rock3.png&quot; periodU=&quot;8000&quot; periodV=&quot;1400&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;1.00&quot; blue=&quot;1.00&quot; alpha=&quot;0.30&quot; texture=&quot;warpdrive:textures/celestial/cloud_small2.png&quot; periodU=&quot;8000&quot; periodV=&quot;1400&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;1.00&quot; blue=&quot;1.00&quot; alpha=&quot;0.20&quot; texture=&quot;warpdrive:textures/celestial/cloud_large1.png&quot; periodU=&quot;-170&quot; periodV=&quot;1050&quot; additive=&quot;true&quot; /&gt; 				&lt;render red=&quot;0.70&quot; green=&quot;0.90&quot; blue=&quot;0.80&quot; alpha=&quot;0.00&quot; texture=&quot;warpdrive:textures/celestial/cloud_medium2.png&quot; periodU=&quot;-172&quot; periodV=&quot;1510&quot; additive=&quot;false&quot; /&gt; 				&lt;render red=&quot;0.50&quot; green=&quot;0.90&quot; blue=&quot;1.00&quot; alpha=&quot;0.09&quot; /&gt; 				&lt;render red=&quot;0.50&quot; green=&quot;0.90&quot; blue=&quot;1.00&quot; alpha=&quot;0.08&quot; /&gt; 				&lt;render red=&quot;0.40&quot; green=&quot;0.90&quot; blue=&quot;1.00&quot; alpha=&quot;0.08&quot; /&gt; 			&lt;/celestialObject&gt; 			 			&lt;celestialObject id=&quot;solar-wasted&quot;&gt; 				&lt;parent&gt; 					&lt;center x=&quot;-9783&quot; z=&quot;16400&quot; /&gt; 				&lt;/parent&gt; 				&lt;size x=&quot;800&quot; z=&quot;800&quot; /&gt;                 &lt;name&gt;Wasted City&lt;/name&gt; 				&lt;description&gt;Ravaged by War.&lt;/description&gt; 				&lt;dimension id=&quot;107&quot; isBreathable=&quot;true&quot; gravity=&quot;normal&quot;&gt; 					&lt;center x=&quot;-831&quot; z=&quot;142&quot; /&gt; 				&lt;/dimension&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;1.00&quot; blue=&quot;1.00&quot; alpha=&quot;1.00&quot; texture=&quot;minecraft:textures/blocks/end_stone.png&quot; periodU=&quot;150&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;1.00&quot; blue=&quot;1.00&quot; alpha=&quot;0.30&quot; texture=&quot;minecraft:textures/blocks/end_stone.png&quot; periodU=&quot;143&quot; periodV=&quot;171&quot; /&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;1.00&quot; blue=&quot;1.00&quot; alpha=&quot;0.25&quot; texture=&quot;minecraft:textures/blocks/obsidian.png&quot; periodU=&quot;137&quot; periodV=&quot;200&quot; /&gt; 				&lt;render red=&quot;0.50&quot; green=&quot;0.50&quot; blue=&quot;0.40&quot; alpha=&quot;0.20&quot; /&gt; 			&lt;/celestialObject&gt; 			  			&lt;celestialObject id=&quot;solar-pluto&quot;&gt; 				&lt;parent&gt; 					&lt;center x=&quot;-42000&quot; z=&quot;-44000&quot; /&gt; 				&lt;/parent&gt; 				&lt;size x=&quot;4000&quot; z=&quot;4000&quot; /&gt; 				&lt;name&gt;Pluto&lt;/name&gt; 				&lt;description&gt;Some are born...to the endless night.&lt;/description&gt; 				&lt;dimension id=&quot;1&quot; isBreathable=&quot;true&quot; gravity=&quot;normal&quot;&gt; 					&lt;center x=&quot;0&quot; z=&quot;0&quot; /&gt; 				&lt;/dimension&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;1.00&quot; blue=&quot;1.00&quot; alpha=&quot;1.00&quot; texture=&quot;minecraft:textures/blocks/end_stone.png&quot; periodU=&quot;8000&quot; periodV=&quot;1400&quot; /&gt; 				&lt;render red=&quot;0.90&quot; green=&quot;1.00&quot; blue=&quot;1.00&quot; alpha=&quot;0.30&quot; texture=&quot;minecraft:textures/blocks/end_stone.png&quot; periodU=&quot;143&quot; periodV=&quot;171&quot; /&gt; 				&lt;render red=&quot;1.00&quot; green=&quot;1.00&quot; blue=&quot;1.00&quot; alpha=&quot;0.25&quot; texture=&quot;minecraft:textures/blocks/obsidian.png&quot; periodU=&quot;137&quot; periodV=&quot;200&quot; /&gt; 				&lt;render red=&quot;0.50&quot; green=&quot;0.50&quot; blue=&quot;0.40&quot; alpha=&quot;0.20&quot; /&gt; 			&lt;/celestialObject&gt; 			 		&lt;/celestialObject&gt; 		 	&lt;/celestialObject&gt; 	 &lt;/worldGeneration&gt;">
        <label>X</label>
        <input type="text" id="xCoord" size="10" placeholder="x">
        <label>Z</label>
        <input type="text" id="zCoord" size="10" placeholder="z">
        
 
        <button type="button" id="clear_button" onclick="document.getElementById('xml_paste_field').value = ''">Clear</button>
        <button type="button" id="refresh_button" onclick="refresh()">Refresh</button>
        <button type="button" id="up_button" onclick="up_level()">Go Up</button>
 
 
 
        <svg id="space" viewBox="-50000 -50000 100000 100000" xmlns="http://www.w3.org/2000/svg">
            
        <image class="bodies" preserveAspectRatio="none" x="-50000" y="-50000" width="100000" height="100000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter1)" opacity="1"></image><image class="bodies" preserveAspectRatio="none" x="-10000" y="-10000" width="20000" height="20000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter2)" opacity="1.00"></image><image class="bodies" preserveAspectRatio="none" x="-10000" y="-10000" width="20000" height="20000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_icy2.png" filter="url(#filter3)" opacity="0.40"></image><image class="bodies" preserveAspectRatio="none" x="-10000" y="-10000" width="20000" height="20000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_metallic1.png" filter="url(#filter4)" opacity="0.48"></image><image class="bodies" preserveAspectRatio="none" x="-10000" y="-10000" width="20000" height="20000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_magma1.png" filter="url(#filter5)" opacity="0.34"></image><image class="bodies" preserveAspectRatio="none" x="-10000" y="-10000" width="20000" height="20000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter6)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="-10000" y="-10000" width="20000" height="20000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter7)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="-10000" y="-10000" width="20000" height="20000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter8)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="11000" y="-13000" width="4000" height="4000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_magma1.png" filter="url(#filter9)" opacity="1.00"></image><image class="bodies" preserveAspectRatio="none" x="11000" y="-13000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter10)" opacity="0.20"></image><image class="bodies" preserveAspectRatio="none" x="11000" y="-13000" width="4000" height="4000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_small2.png" filter="url(#filter11)" opacity="0.05"></image><image class="bodies" preserveAspectRatio="none" x="11000" y="-13000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter12)" opacity="0.12"></image><image class="bodies" preserveAspectRatio="none" x="11000" y="-13000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter13)" opacity="0.11"></image><image class="bodies" preserveAspectRatio="none" x="11000" y="-13000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter14)" opacity="0.10"></image><image class="bodies" preserveAspectRatio="none" x="-22000" y="-20000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter15)" opacity="1.00"></image><image class="bodies" preserveAspectRatio="none" x="-22000" y="-20000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter16)" opacity="0.10"></image><image class="bodies" preserveAspectRatio="none" x="-22000" y="-20000" width="4000" height="4000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_small1.png" filter="url(#filter17)" opacity="0.15"></image><image class="bodies" preserveAspectRatio="none" x="-22000" y="-20000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter18)" opacity="0.12"></image><image class="bodies" preserveAspectRatio="none" x="-22000" y="-20000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter19)" opacity="0.11"></image><image class="bodies" preserveAspectRatio="none" x="-22000" y="-20000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter20)" opacity="0.10"></image><image class="bodies" preserveAspectRatio="none" x="-30000" y="33000" width="4000" height="4000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_island2.png" filter="url(#filter21)" opacity="1.00"></image><image class="bodies" preserveAspectRatio="none" x="-30000" y="33000" width="4000" height="4000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_desert1.png" filter="url(#filter22)" opacity="0.30"></image><image class="bodies" preserveAspectRatio="none" x="-30000" y="33000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter23)" opacity="0.12"></image><image class="bodies" preserveAspectRatio="none" x="-30000" y="33000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter24)" opacity="0.11"></image><image class="bodies" preserveAspectRatio="none" x="-30000" y="33000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter25)" opacity="0.10"></image><image class="bodies" preserveAspectRatio="none" x="-40000" y="30000" width="10000" height="10000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_temperate2.png" filter="url(#filter26)" opacity="1.00"></image><image class="bodies" preserveAspectRatio="none" x="-40000" y="30000" width="10000" height="10000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_island1.png" filter="url(#filter27)" opacity="0.50"></image><image class="bodies" preserveAspectRatio="none" x="-40000" y="30000" width="10000" height="10000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_small1.png" filter="url(#filter28)" opacity="0.15"></image><image class="bodies" preserveAspectRatio="none" x="-40000" y="30000" width="10000" height="10000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_medium1.png" filter="url(#filter29)" opacity="0.15"></image><image class="bodies" preserveAspectRatio="none" x="-40000" y="30000" width="10000" height="10000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_large1.png" filter="url(#filter30)" opacity="0.15"></image><image class="bodies" preserveAspectRatio="none" x="-40000" y="30000" width="10000" height="10000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter31)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="-40000" y="30000" width="10000" height="10000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter32)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="-40000" y="30000" width="10000" height="10000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter33)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="7000" y="32000" width="6000" height="6000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_temperate1.png" filter="url(#filter34)" opacity="1.00"></image><image class="bodies" preserveAspectRatio="none" x="7000" y="32000" width="6000" height="6000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_magma1.png" filter="url(#filter35)" opacity="0.25"></image><image class="bodies" preserveAspectRatio="none" x="7000" y="32000" width="6000" height="6000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_large1.png" filter="url(#filter36)" opacity="0.25"></image><image class="bodies" preserveAspectRatio="none" x="7000" y="32000" width="6000" height="6000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_medium2.png" filter="url(#filter37)" opacity="0.15"></image><image class="bodies" preserveAspectRatio="none" x="7000" y="32000" width="6000" height="6000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter38)" opacity="0.09"></image><image class="bodies" preserveAspectRatio="none" x="7000" y="32000" width="6000" height="6000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter39)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="7000" y="32000" width="6000" height="6000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter40)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="30000" y="10500" width="7000" height="7000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_desert2.png" filter="url(#filter41)" opacity="1.00"></image><image class="bodies" preserveAspectRatio="none" x="30000" y="10500" width="7000" height="7000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter42)" opacity="0.40"></image><image class="bodies" preserveAspectRatio="none" x="30000" y="10500" width="7000" height="7000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_rock3.png" filter="url(#filter43)" opacity="0.30"></image><image class="bodies" preserveAspectRatio="none" x="30000" y="10500" width="7000" height="7000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_small1.png" filter="url(#filter44)" opacity="0.15"></image><image class="bodies" preserveAspectRatio="none" x="30000" y="10500" width="7000" height="7000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_medium1.png" filter="url(#filter45)" opacity="0.15"></image><image class="bodies" preserveAspectRatio="none" x="30000" y="10500" width="7000" height="7000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_large1.png" filter="url(#filter46)" opacity="0.25"></image><image class="bodies" preserveAspectRatio="none" x="30000" y="10500" width="7000" height="7000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter47)" opacity="0.09"></image><image class="bodies" preserveAspectRatio="none" x="30000" y="10500" width="7000" height="7000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter48)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="30000" y="10500" width="7000" height="7000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter49)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="1500" y="-34500" width="4000" height="4000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_temperate3.png" filter="url(#filter50)" opacity="1.00"></image><image class="bodies" preserveAspectRatio="none" x="1500" y="-34500" width="4000" height="4000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_metallic1.png" filter="url(#filter51)" opacity="0.30"></image><image class="bodies" preserveAspectRatio="none" x="1500" y="-34500" width="4000" height="4000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_small2.png" filter="url(#filter52)" opacity="0.15"></image><image class="bodies" preserveAspectRatio="none" x="1500" y="-34500" width="4000" height="4000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_medium2.png" filter="url(#filter53)" opacity="0.15"></image><image class="bodies" preserveAspectRatio="none" x="1500" y="-34500" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter54)" opacity="0.30"></image><image class="bodies" preserveAspectRatio="none" x="1500" y="-34500" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter55)" opacity="0.10"></image><image class="bodies" preserveAspectRatio="none" x="1500" y="-34500" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter56)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="33500" y="-45500" width="5000" height="5000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_oceanic2.png" filter="url(#filter57)" opacity="1.00"></image><image class="bodies" preserveAspectRatio="none" x="33500" y="-45500" width="5000" height="5000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_icy1.png" filter="url(#filter58)" opacity="0.70"></image><image class="bodies" preserveAspectRatio="none" x="33500" y="-45500" width="5000" height="5000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_small2.png" filter="url(#filter59)" opacity="0.15"></image><image class="bodies" preserveAspectRatio="none" x="33500" y="-45500" width="5000" height="5000" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_medium2.png" filter="url(#filter60)" opacity="0.40"></image><image class="bodies" preserveAspectRatio="none" x="33500" y="-45500" width="5000" height="5000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter61)" opacity="0.09"></image><image class="bodies" preserveAspectRatio="none" x="33500" y="-45500" width="5000" height="5000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter62)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="33500" y="-45500" width="5000" height="5000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter63)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="-25750" y="6750" width="3500" height="3500" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/surface_rock3.png" filter="url(#filter64)" opacity="1.00"></image><image class="bodies" preserveAspectRatio="none" x="-25750" y="6750" width="3500" height="3500" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_small2.png" filter="url(#filter65)" opacity="0.30"></image><image class="bodies" preserveAspectRatio="none" x="-25750" y="6750" width="3500" height="3500" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_large1.png" filter="url(#filter66)" opacity="0.20"></image><image class="bodies" preserveAspectRatio="none" x="-25750" y="6750" width="3500" height="3500" href="https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/textures/celestial/cloud_medium2.png" filter="url(#filter67)" opacity="0.00"></image><image class="bodies" preserveAspectRatio="none" x="-25750" y="6750" width="3500" height="3500" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter68)" opacity="0.09"></image><image class="bodies" preserveAspectRatio="none" x="-25750" y="6750" width="3500" height="3500" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter69)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="-25750" y="6750" width="3500" height="3500" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter70)" opacity="0.08"></image><image class="bodies" preserveAspectRatio="none" x="-10183" y="16000" width="800" height="800" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter71)" opacity="1.00"></image><image class="bodies" preserveAspectRatio="none" x="-10183" y="16000" width="800" height="800" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter72)" opacity="0.30"></image><image class="bodies" preserveAspectRatio="none" x="-10183" y="16000" width="800" height="800" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter73)" opacity="0.25"></image><image class="bodies" preserveAspectRatio="none" x="-10183" y="16000" width="800" height="800" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter74)" opacity="0.20"></image><image class="bodies" preserveAspectRatio="none" x="-44000" y="-46000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter75)" opacity="1.00"></image><image class="bodies" preserveAspectRatio="none" x="-44000" y="-46000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter76)" opacity="0.30"></image><image class="bodies" preserveAspectRatio="none" x="-44000" y="-46000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter77)" opacity="0.25"></image><image class="bodies" preserveAspectRatio="none" x="-44000" y="-46000" width="4000" height="4000" href="https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg" filter="url(#filter78)" opacity="0.20"></image><rect class="clickable" x="-50000" y="-50000" width="100000" height="100000" fill="none" pointer-events="visible"><title>Celestial Object ID: solarSystem</title></rect><rect class="clickable" x="-10000" y="-10000" width="20000" height="20000" fill="none" pointer-events="visible"><title>Celestial Object ID: solar-sun</title></rect><rect class="clickable" x="11000" y="-13000" width="4000" height="4000" fill="none" pointer-events="visible"><title>Celestial Object ID: solar-mercury</title></rect><rect class="clickable" x="-22000" y="-20000" width="4000" height="4000" fill="none" pointer-events="visible"><title>Celestial Object ID: solar-venus</title></rect><rect class="clickable" x="-30000" y="33000" width="4000" height="4000" fill="none" pointer-events="visible"><title>Celestial Object ID: space1-moon</title></rect><rect class="clickable" x="-40000" y="30000" width="10000" height="10000" fill="none" pointer-events="visible"><title>Celestial Object ID: solar-earth</title></rect><rect class="clickable" x="7000" y="32000" width="6000" height="6000" fill="none" pointer-events="visible"><title>Celestial Object ID: solar-tropics</title></rect><rect class="clickable" x="30000" y="10500" width="7000" height="7000" fill="none" pointer-events="visible"><title>Celestial Object ID: solar-atum</title></rect><rect class="clickable" x="1500" y="-34500" width="4000" height="4000" fill="none" pointer-events="visible"><title>Celestial Object ID: solar-betweenlands</title></rect><rect class="clickable" x="33500" y="-45500" width="5000" height="5000" fill="none" pointer-events="visible"><title>Celestial Object ID: solar-Glacia</title></rect><rect class="clickable" x="-25750" y="6750" width="3500" height="3500" fill="none" pointer-events="visible"><title>Celestial Object ID: solar-Hilund</title></rect><rect class="clickable" x="-10183" y="16000" width="800" height="800" fill="none" pointer-events="visible"><title>Celestial Object ID: solar-wasted</title></rect><rect class="clickable" x="-44000" y="-46000" width="4000" height="4000" fill="none" pointer-events="visible"><title>Celestial Object ID: solar-pluto</title></rect></svg>
 
        <svg id="filters" xmlns="http://www.w3.org/2000/svg">
            <!-- <filter id="colorFilter">
                <feColorMatrix id="feColorMatrix" type="matrix" 
                    values="
                        1 0 0 0 0,
                        0 1 0 0 0,
                        0 0 1 0 0,
                        0 0 0 1 0
                        "
                ></feColorMatrix>           
            </filter> -->
        <filter class="colors" id="filter1"><feColorMatrix type="matrix" id="feColor78" values="0.0 0 0 0 0,0 0.0 0 0 0,0 0 0.0 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter2"><feColorMatrix type="matrix" id="feColor78" values="0.80 0 0 0 0,0 0.50 0 0 0,0 0 0.20 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter3"><feColorMatrix type="matrix" id="feColor78" values="0.80 0 0 0 0,0 0.70 0 0 0,0 0 0.30 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter4"><feColorMatrix type="matrix" id="feColor78" values="0.80 0 0 0 0,0 0.55 0 0 0,0 0 0.10 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter5"><feColorMatrix type="matrix" id="feColor78" values="0.80 0 0 0 0,0 0.45 0 0 0,0 0 0.30 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter6"><feColorMatrix type="matrix" id="feColor78" values="0.80 0 0 0 0,0 0.50 0 0 0,0 0 0.20 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter7"><feColorMatrix type="matrix" id="feColor78" values="0.75 0 0 0 0,0 0.48 0 0 0,0 0 0.20 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter8"><feColorMatrix type="matrix" id="feColor78" values="0.70 0 0 0 0,0 0.55 0 0 0,0 0 0.20 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter9"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 1.00 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter10"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 1.00 0 0 0,0 0 0.60 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter11"><feColorMatrix type="matrix" id="feColor78" values="0.60 0 0 0 0,0 0.55 0 0 0,0 0 0.20 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter12"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 0.50 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter13"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 0.50 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter14"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 0.50 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter15"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 1.00 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter16"><feColorMatrix type="matrix" id="feColor78" values="0.10 0 0 0 0,0 1.00 0 0 0,0 0 0.80 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter17"><feColorMatrix type="matrix" id="feColor78" values="0.30 0 0 0 0,0 0.95 0 0 0,0 0 0.20 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter18"><feColorMatrix type="matrix" id="feColor78" values="0.60 0 0 0 0,0 0.80 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter19"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 0.80 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter20"><feColorMatrix type="matrix" id="feColor78" values="0.50 0 0 0 0,0 0.80 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter21"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 1.00 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter22"><feColorMatrix type="matrix" id="feColor78" values="0.50 0 0 0 0,0 1.00 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter23"><feColorMatrix type="matrix" id="feColor78" values="0.30 0 0 0 0,0 0.40 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter24"><feColorMatrix type="matrix" id="feColor78" values="0.30 0 0 0 0,0 0.40 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter25"><feColorMatrix type="matrix" id="feColor78" values="0.30 0 0 0 0,0 0.40 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter26"><feColorMatrix type="matrix" id="feColor78" values="0.70 0 0 0 0,0 0.70 0 0 0,0 0 0.70 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter27"><feColorMatrix type="matrix" id="feColor78" values="0.70 0 0 0 0,0 0.70 0 0 0,0 0 0.70 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter28"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 0.95 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter29"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 0.90 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter30"><feColorMatrix type="matrix" id="feColor78" values="0.80 0 0 0 0,0 0.70 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter31"><feColorMatrix type="matrix" id="feColor78" values="0.50 0 0 0 0,0 0.50 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter32"><feColorMatrix type="matrix" id="feColor78" values="0.50 0 0 0 0,0 0.50 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter33"><feColorMatrix type="matrix" id="feColor78" values="0.50 0 0 0 0,0 0.50 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter34"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 1.00 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter35"><feColorMatrix type="matrix" id="feColor78" values="0.00 0 0 0 0,0 0.95 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter36"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 0.90 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter37"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 0.90 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter38"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 0.90 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter39"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 0.90 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter40"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 0.90 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter41"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 1.00 0 0 0,0 0 0.60 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter42"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 1.00 0 0 0,0 0 0.60 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter43"><feColorMatrix type="matrix" id="feColor78" values="0.80 0 0 0 0,0 0.50 0 0 0,0 0 0.60 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter44"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 0.95 0 0 0,0 0 0.60 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter45"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 0.90 0 0 0,0 0 0.60 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter46"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 0.90 0 0 0,0 0 0.60 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter47"><feColorMatrix type="matrix" id="feColor78" values="0.40 0 0 0 0,0 0.50 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter48"><feColorMatrix type="matrix" id="feColor78" values="0.40 0 0 0 0,0 0.50 0 0 0,0 0 0.60 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter49"><feColorMatrix type="matrix" id="feColor78" values="0.40 0 0 0 0,0 0.50 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter50"><feColorMatrix type="matrix" id="feColor78" values="0.60 0 0 0 0,0 0.90 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter51"><feColorMatrix type="matrix" id="feColor78" values="0.60 0 0 0 0,0 0.50 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter52"><feColorMatrix type="matrix" id="feColor78" values="0.70 0 0 0 0,0 0.95 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter53"><feColorMatrix type="matrix" id="feColor78" values="0.70 0 0 0 0,0 0.90 0 0 0,0 0 0.80 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter54"><feColorMatrix type="matrix" id="feColor78" values="0.40 0 0 0 0,0 0.70 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter55"><feColorMatrix type="matrix" id="feColor78" values="0.40 0 0 0 0,0 0.40 0 0 0,0 0 0.40 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter56"><feColorMatrix type="matrix" id="feColor78" values="0.40 0 0 0 0,0 0.30 0 0 0,0 0 0.70 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter57"><feColorMatrix type="matrix" id="feColor78" values="0.00 0 0 0 0,0 0.60 0 0 0,0 0 0.60 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter58"><feColorMatrix type="matrix" id="feColor78" values="0.80 0 0 0 0,0 0.80 0 0 0,0 0 0.80 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter59"><feColorMatrix type="matrix" id="feColor78" values="0.70 0 0 0 0,0 0.95 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter60"><feColorMatrix type="matrix" id="feColor78" values="0.70 0 0 0 0,0 0.90 0 0 0,0 0 0.80 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter61"><feColorMatrix type="matrix" id="feColor78" values="0.40 0 0 0 0,0 0.70 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter62"><feColorMatrix type="matrix" id="feColor78" values="0.40 0 0 0 0,0 0.60 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter63"><feColorMatrix type="matrix" id="feColor78" values="0.40 0 0 0 0,0 0.50 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter64"><feColorMatrix type="matrix" id="feColor78" values="0.70 0 0 0 0,0 0.80 0 0 0,0 0 0.50 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter65"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 1.00 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter66"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 1.00 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter67"><feColorMatrix type="matrix" id="feColor78" values="0.70 0 0 0 0,0 0.90 0 0 0,0 0 0.80 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter68"><feColorMatrix type="matrix" id="feColor78" values="0.50 0 0 0 0,0 0.90 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter69"><feColorMatrix type="matrix" id="feColor78" values="0.50 0 0 0 0,0 0.90 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter70"><feColorMatrix type="matrix" id="feColor78" values="0.40 0 0 0 0,0 0.90 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter71"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 1.00 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter72"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 1.00 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter73"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 1.00 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter74"><feColorMatrix type="matrix" id="feColor78" values="0.50 0 0 0 0,0 0.50 0 0 0,0 0 0.40 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter75"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 1.00 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter76"><feColorMatrix type="matrix" id="feColor78" values="0.90 0 0 0 0,0 1.00 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter77"><feColorMatrix type="matrix" id="feColor78" values="1.00 0 0 0 0,0 1.00 0 0 0,0 0 1.00 0 0,0 0 0 1 0"></feColorMatrix></filter><filter class="colors" id="filter78"><feColorMatrix type="matrix" id="feColor78" values="0.50 0 0 0 0,0 0.50 0 0 0,0 0 0.40 0 0,0 0 0 1 0"></feColorMatrix></filter></svg>
 
        <svg id="reference" xmlns="http://www.w3.org/2000/svg">
            <rect id="whiteSquare" width="10000" height="10000" fill="white"></rect>
        </svg>
 
        <script src="object_files/d3.js"></script>
 
        <script type="application/javascript">
            
            var warpDriveTexturesURL = "https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.12/src/main/resources/assets/warpdrive/";
            var maxX = 10000;
            var maxZ = 10000;
            var currentParent;
            
            //example render
            document.getElementById('xml_paste_field').value =    
'	<celestialObject id="Hyperspace">  ' +
'		<size x="200000" z="200000" />  ' +
'		<name>Hyperspace</name>  ' +
'		<description>Your ship warp bubble is your\nonly protection.</description>  ' +
'		  ' +
'		<dimension id="-100" isBreathable="false" isHyperspace="true" gravity="legacyHyperspace">  ' +
'			<center x="0" z="0" />  ' +
'			<provider type="WarpDriveHyperspace" />  ' +
'		</dimension>  ' +
'		  ' +
'		<skybox>  ' +
'			<backgroundColor red="1.0" green="0.0" blue="0.0" />  ' +
'			<starBrightnessBase>0.2</starBrightnessBase>  ' +
'			<starBrightnessVanilla>0.0</starBrightnessVanilla>  ' +
'			<celestialObjectOpacity>0.3</celestialObjectOpacity>  ' +
'			<fogColor red="0.15" green="0.0" blue="0.0" />  ' +
'			<fogFactor red="0.0" green="0.0" blue="0.0" />  ' +
'		</skybox>  ' +
'		  ' +
'		<celestialObject id="solarSystem">  ' +
'			<parent>  ' +
'				<center x="-30000" z="-30000" />  ' +
'			</parent>  ' +
'			<size x="100000" z="100000" />  ' +
'			<name>Space</name>  ' +
'			<description>The void, filled with §6resources§r.</description>  ' +
'			<dimension id="-101" isBreathable="false" gravity="legacySpace">  ' +
'				<center x="0" z="0" />  ' +
'				<provider type="WarpDriveSpace" />  ' +
'				<generate group="moon" ratio="0.00076" />  ' +
'				<generate group="asteroid" ratio="0.00340" />  ' +
'				<generate group="asteroids_field" ratio="0.00080" />  ' +
'			</dimension>  ' +
'			  ' +
'			<skybox>  ' +
'				<backgroundColor red="0.0" green="0.0" blue="0.0" />  ' +
'				<starBrightnessBase>0.9</starBrightnessBase>  ' +
'				<starBrightnessVanilla>0.0</starBrightnessVanilla>  ' +
'				<celestialObjectOpacity>1.0</celestialObjectOpacity>  ' +
'				<fogColor red="0.0" green="0.0" blue="0.0" />  ' +
'				<fogFactor red="0.0" green="0.0" blue="0.0" />  ' +
'			</skybox>  ' +
'			  ' +
'			<celestialObject id="solar-sun">  ' +
'				<parent>  ' +
'					<center x="0" z="0" />  ' +
'				</parent>  ' +
'				<size x="20000" z="20000" />  ' +
'				<render red="0.80" green="0.50" blue="0.20" alpha="1.00" texture="" />  ' +
'				<render red="0.80" green="0.70" blue="0.30" alpha="0.40" texture="warpdrive:textures/celestial/surface_icy2.png" periodU="-20" periodV="104" additive="true" />  ' +
'				<render red="0.80" green="0.55" blue="0.10" alpha="0.48" texture="warpdrive:textures/celestial/surface_metallic1.png" periodU="-40" periodV="140" additive="true" />  ' +
'				<render red="0.80" green="0.45" blue="0.30" alpha="0.34" texture="warpdrive:textures/celestial/surface_magma1.png" periodU="24" periodV="-35" additive="true" />  ' +
'				<render red="0.80" green="0.50" blue="0.20" alpha="0.08" texture="" />  ' +
'				<render red="0.75" green="0.48" blue="0.20" alpha="0.08" texture="" />  ' +
'				<render red="0.70" green="0.55" blue="0.20" alpha="0.08" texture="" />  ' +
'			</celestialObject>  ' +
'			  ' +
'			<celestialObject id="solar-mercury">  ' +
'				<parent>  ' +
'					<center x="20000" z="-15000" />  ' +
'				</parent>  ' +
'				<size x="4000" z="4000" />  ' +
'				<name>Mercury</name>  ' +
'				<description>Still a bit cold... not.</description>  ' +
'				<!--  ' +
'				<dimension id="-1" isBreathable="true" gravity="normal">  ' +
'					<center x="0" z="0" />  ' +
'				</dimension>  ' +
'				-->  ' +
'				<render red="1.00" green="1.00" blue="1.00" alpha="1.00" texture="warpdrive:textures/celestial/surface_magma1.png" periodU="-1247" periodV="-807" />  ' +
'				<render red="1.00" green="1.00" blue="1.00" alpha="0.10" texture="minecraft:textures/blocks/netherrack.png" periodU="-21500" />  ' +
'				<render red="1.00" green="0.50" blue="0.50" alpha="0.12" />  ' +
'				<render red="1.00" green="0.50" blue="0.50" alpha="0.11" />  ' +
'				<render red="1.00" green="0.50" blue="0.50" alpha="0.10" />  ' +
'			</celestialObject>  ' +
'			  ' +
'			<celestialObject id="solar-venus">  ' +
'				<parent>  ' +
'					<center x="-20000" z="-25000" />  ' +
'				</parent>  ' +
'				<size x="4000" z="4000" />  ' +
'				<name>Venus</name>  ' +
'				<description>Humanity nuclear garbage depot, open 24/7, might still be liveable...</description>  ' +
'				<dimension id="4598" isBreathable="true" gravity="normal">  ' +
'					<center x="0" z="0" />  ' +
'				</dimension>  ' +
'				<render red="1.00" green="1.00" blue="1.00" alpha="1.00" texture="nuclearcraft:textures/blocks/dry_earth.png" periodV="815" />  ' +
'				<render red="1.00" green="1.00" blue="1.00" alpha="0.10" texture="minecraft:textures/blocks/glowstone.png" periodU="24500" />  ' +
'				<render red="1.00" green="0.50" blue="0.50" alpha="0.12" />  ' +
'				<render red="1.00" green="0.50" blue="0.50" alpha="0.11" />  ' +
'				<render red="1.00" green="0.50" blue="0.50" alpha="0.10" />  ' +
'			</celestialObject>  ' +
'			  ' +
'			<celestialObject id="space1-moon">  ' +
'				<parent>  ' +
'					<center x="-28000" z="35000" />  ' +
'				</parent>  ' +
'				<size x="4000" z="4000" />  ' +
'				<name>The Moon</name>  ' +
'				<description>It was nice after the terraforming... until it blew off and became even better!</description>  ' +
'				<dimension id="130" isBreathable="true" gravity="normal">  ' +
'					<center x="0" z="0" />  ' +
'				</dimension>  ' +
'				<render red="1.00" green="1.00" blue="0.50" alpha="1.00" texture="warpdrive:textures/celestial/surface_island2.png" />  ' +
'				<render red="0.50" green="1.00" blue="0.50" alpha="0.30" texture="warpdrive:textures/celestial/surface_desert1.png" periodU="21500" />  ' +
'				<render red="0.30" green="0.40" blue="0.50" alpha="0.12" />  ' +
'				<render red="0.30" green="0.40" blue="0.50" alpha="0.11" />  ' +
'				<render red="0.30" green="0.40" blue="0.50" alpha="0.10" />  ' +
'			</celestialObject>  ' +
'			  ' +
'			<celestialObject id="solar-earth">  ' +
'				<parent>  ' +
'					<center x="-35000" z="35000" />  ' +
'				</parent>  ' +
'				<size x="10000" z="10000" />  ' +
'				<name>Undead Earth</name>  ' +
'				<description>Zombies took it over, space is much safer than that</description>  ' +
'				<dimension id="0" isBreathable="true" gravity="normal">  ' +
'					<center x="0" z="0" />  ' +
'				</dimension>  ' +
'				<render red="0.70" green="0.70" blue="0.70" alpha="1.00" texture="warpdrive:textures/celestial/surface_temperate2.png" />  ' +
'				<render red="0.90" green="0.95" blue="1.00" alpha="0.15" texture="warpdrive:textures/celestial/cloud_small1.png" periodU="100" periodV="1100" additive="true" />  ' +
'				<render red="0.90" green="0.90" blue="1.00" alpha="0.15" texture="warpdrive:textures/celestial/cloud_medium1.png" periodU="300" periodV="1500" additive="false" />  ' +
'				<render red="0.80" green="0.70" blue="1.00" alpha="0.15" texture="warpdrive:textures/celestial/cloud_large1.png" periodU="500" periodV="2100" additive="false" />  ' +
'				<render red="0.50" green="0.50" blue="1.00" alpha="0.08" />  ' +
'				<render red="0.50" green="0.50" blue="1.00" alpha="0.08" />  ' +
'				<render red="0.50" green="0.50" blue="1.00" alpha="0.08" />  ' +
'				  ' +
'				<celestialObject id="earth-nether">  ' +
'					<parent>  ' +
'						<center x="0" z="0" />  ' +
'					</parent>  ' +
'					<size x="2500" z="2500" />  ' +
'					<dimension id="-1" isBreathable="true" gravity="normal">  ' +
'						<center x="0" z="0" />  ' +
'					</dimension>  ' +
'				</celestialObject>  ' +
'				  ' +
'			</celestialObject>  ' +
'			  ' +
'			<celestialObject id="solar-tropics">  ' +
'				<parent>  ' +
'					<center x="20000" z="35000" />  ' +
'				</parent>  ' +
'				<size x="8000" z="8000" />  ' +
'				<name>Tropics</name>  ' +
'				<description>Summer spacecamp.</description>  ' +
'				<dimension id="-127" isBreathable="true" gravity="normal">  ' +
'					<center x="0" z="0" />  ' +
'				</dimension>  ' +
'				<render red="1.00" green="0.60" blue="0.50" alpha="1.00" texture="warpdrive:textures/celestial/surface_island1.png" periodU="-180" periodV="785" />  ' +
'				<render red="0.90" green="0.95" blue="1.00" alpha="0.15" texture="warpdrive:textures/celestial/surface_magma1.png" periodU="-168" periodV="-1550" additive="false" />  ' +
'				<render red="0.90" green="0.90" blue="1.00" alpha="0.15" texture="warpdrive:textures/celestial/cloud_large2.png" periodU="172" periodV="1710" additive="true" />  ' +
'				<render red="1.00" green="0.50" blue="0.40" alpha="0.09" />  ' +
'				<render red="1.00" green="0.50" blue="0.40" alpha="0.08" />  ' +
'				<render red="1.00" green="0.50" blue="0.40" alpha="0.08" />  ' +
'			</celestialObject>  ' +
'			  ' +
'			<celestialObject id="solar-atum">  ' +
'				<parent>  ' +
'					<center x="33500" z="6200" />  ' +
'				</parent>  ' +
'				<size x="7000" z="7000" />  ' +
'				<name>Atum</name>  ' +
'				<description>Space-Camel paradise.</description>  ' +
'				<dimension id="17" isBreathable="true" gravity="normal">  ' +
'					<center x="0" z="0" />  ' +
'				</dimension>  ' +
'				<render red="1.00" green="1.00" blue="1.00" alpha="1.00" texture="warpdrive:textures/celestial/surface_oceanic2.png" periodU="210" periodV="815" />  ' +
'				<render red="0.90" green="0.95" blue="1.00" alpha="0.15" texture="warpdrive:textures/celestial/cloud_small1.png" periodU="180" periodV="1100" additive="false" />  ' +
'				<render red="0.90" green="0.90" blue="1.00" alpha="0.15" texture="warpdrive:textures/celestial/cloud_medium1.png" periodU="312" periodV="1500" additive="true" />  ' +
'				<render red="0.40" green="0.50" blue="1.00" alpha="0.09" />  ' +
'				<render red="0.40" green="0.50" blue="1.00" alpha="0.08" />  ' +
'				<render red="0.40" green="0.50" blue="1.00" alpha="0.08" />  ' +
'			</celestialObject>  ' +
'			  ' +
'			<celestialObject id="solar-betweenlands">  ' +
'				<parent>  ' +
'					<center x="3500" z="-38500" />  ' +
'				</parent>  ' +
'				<size x="4000" z="4000" />  ' +
'				<name>BetweenLands</name>  ' +
'				<description>Lost in time.</description>  ' +
'				<dimension id="20" isBreathable="true" gravity="normal">  ' +
'					<center x="0" z="0" />  ' +
'				</dimension>  ' +
'				<render red="0.80" green="1.00" blue="0.80" alpha="1.00" texture="warpdrive:textures/celestial/surface_temperate3.png" periodU="-180" periodV="785" />  ' +
'				<render red="0.70" green="0.95" blue="0.50" alpha="0.15" texture="warpdrive:textures/celestial/cloud_small2.png" periodU="-170" periodV="1050" additive="false" />  ' +
'				<render red="0.70" green="0.90" blue="0.80" alpha="0.15" texture="warpdrive:textures/celestial/cloud_medium2.png" periodU="-172" periodV="1510" additive="true" />  ' +
'				<render red="0.40" green="0.70" blue="1.00" alpha="0.09" />  ' +
'				<render red="0.40" green="0.60" blue="1.00" alpha="0.08" />  ' +
'				<render red="0.40" green="0.50" blue="1.00" alpha="0.08" />  ' +
'			</celestialObject>  ' +
'			  ' +
'			<!-- Pluto is The End. Its a far virtual planet. -->   ' +
'			<celestialObject id="solar-pluto">  ' +
'				<parent>  ' +
'					<center x="90000" z="70000" />  ' +
'				</parent>  ' +
'				<size x="4000" z="4000" />  ' +
'				<nodimension id="1" isBreathable="true" gravity="normal">  ' +
'					<center x="0" z="0" />  ' +
'				</nodimension>  ' +
'				<render red="1.00" green="1.00" blue="1.00" alpha="1.00" texture="minecraft:textures/blocks/end_stone.png" periodU="150" />  ' +
'				<render red="0.90" green="1.00" blue="1.00" alpha="0.30" texture="minecraft:textures/blocks/end_stone.png" periodU="143" periodV="171" />  ' +
'				<render red="1.00" green="1.00" blue="1.00" alpha="0.25" texture="minecraft:textures/blocks/obsidian.png" periodU="137" periodV="200" />  ' +
'				<render red="0.50" green="0.50" blue="0.40" alpha="0.20" />  ' +
'			</celestialObject>  ' +
'			  ' +
'		</celestialObject>  ' +
'		  ' +
'	</celestialObject>  ' +
'	  ' +
'</worldGeneration>  '; 
                 
                 refresh();
 
            function parseField()
            {
                var text = document.getElementById('xml_paste_field').value;
                var parser = new DOMParser();
                var xmlDoc = parser.parseFromString(text, "text/xml");
                
                return xmlDoc;
            }
 
            function refresh() {
 
                var doc = parseField();
 
                var parent = doc.getElementsByTagName("celestialObject")[0];
                //alert(parent);    
                drawMap(parent);        
                
            }
            
            function up_level(){
                var doc = parseField()
                
                var parent = doc.getElementById(currentParent).parentNode;
                
                drawMap(parent);
            }
 
 
            function planetClick(id) {
            
                var doc = parseField();
 
                var parent = doc.getElementById(id);
                
                drawMap(parent);
 
            }
 
            function clearMap() {
                var svg = d3.select('#space');
                svg.selectAll("*").remove();
                
                var filters = d3.select('#filters');
                filters.selectAll("*").remove();
            }
 
            function drawRect(rectArray) {
                var svg = d3.select('#space');
                svg.selectAll('rect.shape')
                    .data(rectArray)
                    .enter()
                    .append('rect')
                    .attr("class", "shape")
                    .attr('x', function (d) { return d.xpos; })
                    .attr('y', function (d) { return d.ypos; })
                    .attr('width', function (d) { return d.width; })
                    .attr('height', function (d) { return d.height; })
                    .attr('fill', function (d) { return d.color; })
                    .attr('opacity', function (d) { return d.alpha; });
            }
 
            function drawImage(imageArray) {
 
                /* d3.select('#feColorMatrix').attr('values',
                    '' + imageArray.red + ' 0 0 0 0,'
                    + '0 ' + imageArray.green + ' 0 0 0,'
                    + '0 0 ' + imageArray.blue + ' 0 0,'
                    + '0 0 0 1 0'
                );  */
                
                var i = 0;
                
                filterArray = imageArray;
                
                var filters = d3.select('#filters');
                filters.selectAll('filter.colors')
                    .data(filterArray)
                    .enter()
                    .append('filter')
                    .attr('class', "colors")
                    .attr('id', function(d) {i++; return 'filter' + i;})
                    .append('feColorMatrix')
                    .attr('type' , 'matrix')
                    .attr('id', 'feColor' + i)
                    .attr('values' , function(d) {return '' + d.red + ' 0 0 0 0,' + '0 ' + d.green + ' 0 0 0,' + '0 0 ' + d.blue + ' 0 0,' + '0 0 0 1 0' ;});
                
                i = 0;
                
                var svg = d3.select('#space');
                
                svg.attr('viewBox', function(d) {return '' + -maxX/2 + ' ' + -maxZ/2 + ' ' + maxX + ' ' + maxZ + '' ;});
                //svg.attr('viewBox', '-50000 -50000 100000 100000' );
 
                
                svg.selectAll('image.bodies')
                    .data(imageArray)
                    .enter()
                    .append('image')
                    .attr("class", "bodies")
                    .attr("preserveAspectRatio","none")
                    .attr('x', function (d) { return d.xpos; })
                    .attr('y', function (d) { return d.ypos; })
                    .attr('width', function (d) { return d.width; })
                    .attr('height', function (d) { return d.height; })
                    .attr('href', function (d) { return d.link; })
                    .attr('filter', function(d) { i++; return 'url(#filter' + i + ')';})
                    .attr('opacity', function (d) { return d.alpha; });
 
            }
 
            function drawClickable(clickableArray) {
 
                var svg = d3.select('#space');
                svg.selectAll('rect.clickable')
                    .data(clickableArray)
                    .enter()
                    .append('rect')
                    .attr("class", "clickable")
                    .attr('x', function (d) { return d.xpos; })
                    .attr('y', function (d) { return d.ypos; })
                    .attr('width', function (d) { return d.width; })
                    .attr('height', function (d) { return d.height; })
                    .attr('fill', 'none' )
                    .attr('pointer-events', 'visible')
                    .on('click', function (d) { planetClick(d.id); })
                    .append('svg:title')
                        .text(function (d) { return 'Celestial Object ID: ' + d.id });
            }
                
            function drawMap(parent){
                
                
                var parentID = parent.getAttribute("id");
                //alert(parentID);
                currentParent = parentID;
                var parentLength = parent.childNodes.length;
                //alert(parentLength);
                var child = parent.firstChild;
                //alert(child.nodeName);
 
                var parentWidth = parent.getElementsByTagName("size")[0].getAttribute("x");
                var parentHeight = parent.getElementsByTagName("size")[0].getAttribute("z");
                
                maxX = parentWidth;
                maxZ = parentHeight;
 
                if (parent.getElementsByTagName("skybox")[0]) {
                    parentRed = parent.getElementsByTagName("skybox")[0].getElementsByTagName("backgroundColor")[0].getAttribute("red");
                    //alert(parentRed);
                    parentGreen = parent.getElementsByTagName("skybox")[0].getElementsByTagName("backgroundColor")[0].getAttribute("green");
                    parentBlue = parent.getElementsByTagName("skybox")[0].getElementsByTagName("backgroundColor")[0].getAttribute("blue");
                    parentColor = "rgb(" + parentRed * 255 + " , " + parentGreen * 255 + " , " + parentBlue * 255 + ")";
                    //alert(parentColor);
                }
                else if (parent.getElementsByTagName("render")[0]) {
                    parentRed = parent.getElementsByTagName("render")[0].getAttribute("red");
                    //alert(parentRed);
                    parentGreen = parent.getElementsByTagName("render")[0].getAttribute("green");
                    parentBlue = parent.getElementsByTagName("render")[0].getAttribute("blue");
                    parentColor = "rgb(" + parentRed *255+ " , " + parentGreen*255 + " , " + parentBlue*255 + ")";
                }
                else {
                    parentRed = 1;
                    parentGreen = 1;
                    parentBlue = 1;
                    parentColor = "black";
                    //alert(parentColor);
                }
 
            
                parentAlpha = 1;
                parentLink = "https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg"
                //parentLink = "https://www.fg-a.com/wallpapers/white-stone-1280.jpg"
                
                
                
                <!-- var celestialObjects = [{ -->
                    <!-- xpos: -500, -->
                    <!-- ypos: -500, -->
                    <!-- width: 1000, -->
                    <!-- height: 1000, -->
                    <!-- red: parentRed, -->
                    <!-- green: parentGreen, -->
                    <!-- blue: parentBlue, -->
                    <!-- alpha: parentAlpha,  -->
                    <!-- link: parentLink -->
                <!-- }]; -->
                
                <!-- var clickableObjects = [{  -->
                    <!-- id: parentID, -->
                    <!-- name: parentID, -->
                    <!-- xpos: -500, -->
                    <!-- ypos: -500, -->
                    <!-- width: 1000, -->
                    <!-- height: 1000, -->
                <!-- }]; -->
                
                var maxSide;
                if(maxX > maxZ) {
                    maxSide = maxX;
                }
                else {
                    maxSide = maxZ;
                }
                
                <!-- var celestialObjects = [{ -->
                    <!-- xpos: -maxSide/2, -->
                    <!-- ypos: -maxSide/2, -->
                    <!-- width: maxSide, -->
                    <!-- height: maxSide, -->
                    <!-- red: .5, -->
                    <!-- green: .5, -->
                    <!-- blue: .5, -->
                    <!-- alpha: parentAlpha, -->
                    <!-- link: parentLink -->
                <!-- }]; -->
                
                <!-- var clickableObjects = [{  -->
                    <!-- xpos: -maxSide/2, -->
                    <!-- ypos: -maxSide/2, -->
                    <!-- width: maxSide, -->
                    <!-- height: maxSide, -->
                <!-- }]; -->
                
                <!-- celestialObjects.push({  -->
                    <!-- xpos: -parentWidth/2, -->
                    <!-- ypos: -parentHeight/2, -->
                    <!-- width: parentWidth, -->
                    <!-- height: parentHeight, -->
                    <!-- red: parentRed, -->
                    <!-- green: parentGreen, -->
                    <!-- blue: parentBlue, -->
                    <!-- alpha: parentAlpha,  -->
                    <!-- link: parentLink -->
                <!-- }); -->
                
                <!-- clickableObjects.push[{  -->
                    <!-- id: parentID, -->
                    <!-- name: parentID, -->
                    <!-- xpos: -parentWidth/2, -->
                    <!-- ypos: -parentHeight/2, -->
                    <!-- width: parentWidth, -->
                    <!-- height: parentHeight -->
                <!-- }); -->
                
 
    
                var celestialObjects = [{
                    xpos: -parentWidth/2,
                    ypos: -parentHeight/2,
                    width: parentWidth,
                    height: parentHeight,
                    red: parentRed,
                    green: parentGreen,
                    blue: parentBlue,
                    alpha: parentAlpha, 
                    link: parentLink
                }];
                
                var clickableObjects = [{ 
                    id: parentID,
                    name: parentID,
                    xpos: -parentWidth/2,
                    ypos: -parentHeight/2,
                    width: parentWidth,
                    height: parentHeight
                }];
 
 
                for (i = 0; i < parentLength; i++) {
                    if (child.nodeName == "celestialObject") {
                        childID = child.getAttribute("id");
                        //alert(childID);
                        childWidth = child.getElementsByTagName("size")[0].getAttribute("x") / parentWidth * 100;
                        childWidth = child.getElementsByTagName("size")[0].getAttribute("x");
                        //alert(childWidth);
                        childHeight = child.getElementsByTagName("size")[0].getAttribute("z") / parentHeight * 100;
                        childHeight = child.getElementsByTagName("size")[0].getAttribute("z");
                        childX = child.getElementsByTagName("parent")[0].getElementsByTagName("center")[0].getAttribute("x") / parentWidth * 100 - 0.5 * childWidth;
                        childZ = child.getElementsByTagName("parent")[0].getElementsByTagName("center")[0].getAttribute("z") / parentHeight * 100 - 0.5 * childHeight;
                        childX = child.getElementsByTagName("parent")[0].getElementsByTagName("center")[0].getAttribute("x") - 0.5 * childWidth;
                        childZ = child.getElementsByTagName("parent")[0].getElementsByTagName("center")[0].getAttribute("z") - 0.5 * childHeight;
 
                        //alert(child.getElementsByTagName("skybox")[0]);
 
                        
                        if (child.getElementsByTagName("skybox")[0]) {
                            childRed = child.getElementsByTagName("skybox")[0].getElementsByTagName("backgroundColor")[0].getAttribute("red")
                            childGreen = child.getElementsByTagName("skybox")[0].getElementsByTagName("backgroundColor")[0].getAttribute("green");
                            childBlue = child.getElementsByTagName("skybox")[0].getElementsByTagName("backgroundColor")[0].getAttribute("blue");
                            childColor = "rgb(" + childRed* 255; + " , " + childGreen* 255; + " , " + childBlue* 255; + ")";
                            childAlpha = 1;
                            childLink = "https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg";
                            
                            celestialObjects.push({ 
                                xpos: childX,
                                ypos: childZ,
                                width: childWidth,
                                height: childHeight,
                                red: childRed,
                                green: childGreen,
                                blue: childBlue,
                                alpha: childAlpha, 
                                link: childLink 
                            });
                        }
                            
                        else if (child.getElementsByTagName("render")[0]) {
                            //alert(childID);
                            for(n = 0; n < child.getElementsByTagName("render").length; n ++)
                            //alert(n);
                            {
                                if (child.getElementsByTagName("render")[n].getAttribute("texture")){
                                    linkSplit = child.getElementsByTagName("render")[n].getAttribute("texture").split(':');
                                    if(linkSplit[0] == 'warpdrive') {
                                        childLink = warpDriveTexturesURL + linkSplit[1];
                                    }
                                    else{ 
                                        childLink = "https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg";
                                    }
                                    //alert(childLink)
                                }
                            
                                else {
                                    childLink = "https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg";
                                }
                            
                                childRed = child.getElementsByTagName("render")[n].getAttribute("red");
                                childGreen = child.getElementsByTagName("render")[n].getAttribute("green");
                                childBlue = child.getElementsByTagName("render")[n].getAttribute("blue");
                                childColor = "rgb(" + childRed* 255 + " , " + childGreen* 255 + " , " + childBlue* 255 + ")";
                                childAlpha = child.getElementsByTagName("render")[n].getAttribute("alpha");
                                
                                celestialObjects.push({ 
                                        xpos: childX,
                                        ypos: childZ,
                                        width: childWidth,
                                        height: childHeight,
                                        red: childRed,
                                        green: childGreen,
                                        blue: childBlue,
                                        alpha: childAlpha, 
                                        link: childLink 
                                    });
                            }
                        }
                        else {
                            childRed = 1;
                            childGreen = 1;
                            childBlue = 1;
                            childColor = "black";
                            childAlpha = 1;
                            //alert(childColor);
                            
                            childLink = "https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/37/2014/06/05162439/White-Square.jpg";
                            
                            celestialObjects.push({ 
                                xpos: childX,
                                ypos: childZ,
                                width: childWidth,
                                height: childHeight,
                                red: childRed,
                                green: childGreen,
                                blue: childBlue,
                                alpha: childAlpha, 
                                link: childLink 
                            });
                        }   
 
                        clickableObjects.push({ 
                                id: childID,
                                name: childID,
                                xpos: childX,
                                ypos: childZ,
                                width: childWidth,
                                height: childHeight,
                            });
                    
                        
                    }
                    child = child.nextSibling;
                }
 
                
                
                clearMap();
 
                drawImage(celestialObjects);
                drawClickable(clickableObjects);
            }
            
            space.addEventListener('mousemove', e => {
                
                
                var dim = space.getBoundingClientRect();
                document.getElementById('xCoord').value = (((e.clientX - dim.left  ) / dim.right) * maxX) - maxX/2;
                document.getElementById('zCoord').value = (((e.clientY - dim.top ) / dim.right) * maxZ) - maxZ/2;
                
            });
                        
        </script>
    
</body></html>`