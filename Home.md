Welcome to the GM Sprite Collision wiki!

## Function Listings

`place_sprite_meeting(xx, yy, sprite, object, [angle], [xscale], [yscale], [frame])`: Return whether placing the sprite at the given point would collide with the target object.

![Illustration for place_sprite_meeting](https://raw.githubusercontent.com/wiki/dicksonlaw583/GMSpriteCollision/img/place_sprite_meeting.png)

`instance_place_sprite(xx, yy, sprite, object, [angle], [xscale], [yscale], [frame])`: Return the colliding instance when placing the sprite at the given point, otherwise noone.

![Illustration for instance_place_sprite](https://raw.githubusercontent.com/wiki/dicksonlaw583/GMSpriteCollision/img/instance_place_sprite.png)

`instance_place_sprite_list(xx, yy, sprite, object, list, ordered, [angle], [xscale], [yscale], [frame])`: Push into a list all instances colliding with a sprite placed at the given point, then return the number of instances found.

![Illustration for instance_place_sprite_list](https://raw.githubusercontent.com/wiki/dicksonlaw583/GMSpriteCollision/img/instance_place_sprite_list.png)

`place_sprite_free(xx, yy, sprite, [angle], [xscale], [yscale], [frame])`: Return whether placing the sprite at the given point is collision-free against solids.

![Illustration for place_sprite_free](https://raw.githubusercontent.com/wiki/dicksonlaw583/GMSpriteCollision/img/place_sprite_free.png)

`position_meeting_sprite(px, py, sprite, xx, yy, [angle], [xscale], [yscale], [frame])`: Return whether a point (px, py) collides with the sprite put at (xx, yy).

![Illustration for position_meeting_sprite](https://raw.githubusercontent.com/wiki/dicksonlaw583/GMSpriteCollision/img/position_meeting_sprite.png)

`collision_point_sprite(px, py, precise, sprite, xx, yy, [angle], [xscale], [yscale], [frame])`: Return whether a point (px, py) collides with the sprite put at (xx, yy).

![Illustration for collision_point_sprite](https://raw.githubusercontent.com/wiki/dicksonlaw583/GMSpriteCollision/img/collision_point_sprite.png)

`collision_circle_sprite(cx, cy, radius, precise, sprite, xx, yy, [angle], [xscale], [yscale], [frame])`: Return whether a circle centered at (cx, cy) with radius rad collides with the sprite put at (xx, yy).

![Illustration for collision_circle_sprite](https://raw.githubusercontent.com/wiki/dicksonlaw583/GMSpriteCollision/img/collision_circle_sprite.png)

`collision_ellipse_sprite(px1, py1, px2, py2, precise, sprite, xx, yy, [angle], [xscale], [yscale], [frame])`: Return whether an ellipse from (px1, py1) to (px2, py2) collides with the sprite put at (xx, yy).

![Illustration for collision_ellipse_sprite](https://raw.githubusercontent.com/wiki/dicksonlaw583/GMSpriteCollision/img/collision_ellipse_sprite.png)

`collision_line_sprite(px1, py1, px2, py2, precise, sprite, xx, yy, [angle], [xscale], [yscale], [frame])`: Return whether a line segment from (px1, py1) to (px2, py2) collides with the sprite put at (xx, yy).

![Illustration for collision_line_sprite](https://raw.githubusercontent.com/wiki/dicksonlaw583/GMSpriteCollision/img/collision_line_sprite.png)

`collision_rectangle_sprite(px1, py1, px2, py2, precise, sprite, xx, yy, [angle], [xscale], [yscale], [frame])`: Return whether a rectangle from (px1, py1) to (px2, py2) collides with the sprite put at (xx, yy).

![Illustration for collision_rectangle_sprite](https://raw.githubusercontent.com/wiki/dicksonlaw583/GMSpriteCollision/img/collision_rectangle_sprite.png)