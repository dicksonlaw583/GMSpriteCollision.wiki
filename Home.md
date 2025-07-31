Welcome to the GM Sprite Collision wiki!

## Function Listings

- `place_sprite_meeting(xx, yy, sprite, object, [angle], [xscale], [yscale], [frame])`: Return whether placing the sprite at the given point would collide with the target object.
- `instance_place_sprite(xx, yy, sprite, object, [angle], [xscale], [yscale], [frame])`: Return the colliding instance when placing the sprite at the given point, otherwise noone.
- `instance_place_sprite_list(xx, yy, sprite, object, list, ordered, [angle], [xscale], [yscale], [frame])`: Push into a list all instances colliding with a sprite placed at the given point, then return the number of instances found.
- `place_sprite_free(xx, yy, sprite, [angle], [xscale], [yscale], [frame])`: Return whether placing the sprite at the given point is collision-free against solids.
- `position_meeting_sprite(px, py, sprite, xx, yy, [angle], [xscale], [yscale], [frame])`: Return whether a point (px, py) collides with the sprite put at (xx, yy).
- `collision_point_sprite(px, py, precise, sprite, xx, yy, [angle], [xscale], [yscale], [frame])`: Return whether a point (px, py) collides with the sprite put at (xx, yy).
- `collision_circle_sprite(cx, cy, radius, precise, sprite, xx, yy, [angle], [xscale], [yscale], [frame])`: Return whether a circle centered at (cx, cy) with radius rad collides with the sprite put at (xx, yy).
- `collision_ellipse_sprite(px1, py1, px2, py2, precise, sprite, xx, yy, [angle], [xscale], [yscale], [frame])`: Return whether an ellipse from (px1, py1) to (px2, py2) collides with the sprite put at (xx, yy).
- `collision_line_sprite(px1, py1, px2, py2, precise, sprite, xx, yy, [angle], [xscale], [yscale], [frame])`: Return whether a line segment from (px1, py1) to (px2, py2) collides with the sprite put at (xx, yy).
- `collision_rectangle_sprite(px1, py1, px2, py2, precise, sprite, xx, yy, [angle], [xscale], [yscale], [frame])`: Return whether a rectangle from (px1, py1) to (px2, py2) collides with the sprite put at (xx, yy).