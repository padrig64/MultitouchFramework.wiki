-

The framework lets you connect a series of blocks together to process the touch input. Blocks may be used to produce cursors that are representing contacts with the touch surface and that will be further processed, to filter the cursors, to remove useless events, to re-schedule further treatment on other threads, to dispatch/associate the cursors to different touch targets (understand regions) on the screen, to recognize gestures, to add inertia, etc.

Typically, a block can only be queued to a single other block. However, stateless blocks could potentially be queued to several other blocks. Also, several blocks can be queued to a same block. Therefore, the flow of touch data (e.g. cursors) can be seen as a river with its bifurcations.

The input of the blocks are the output of the block(s) they are queued to. Blocks produce output to be used by queued blocks.

# Blocks

An example of sequence of blocks is the following:
Input => BoundingBoxFilter => NoChangeFilter => CursorToTouchTargetDispatcher => TouchTargetFilter <n> => GestureRecognizer <n> => GestureInterniaFilter => GestureListener <n>

Below is a description of all the blocks you can find in the MultitouchFramework.

## Input

Input blocks are the source blocks that produce cursors representing contacts with the touch surface.

The following input blocks are currently available:
* **TuioSource**: this block receives input data from a TUIO server and produces Cursors to be processed by the sub-sequent blocks.

The following input blocks are expected in the future:
* _WindowsTouchSource_: this block is meant to produce Cursors from Windows Touch events. It is therefore dedicated to the Windows platform only.
* _OSXSource_: this block is meant to produce Cursors from a Magic Trackpad, Magic Mouse or simply a MacBook's trackpad. It is therefore dedicated to the OS X platform only.

## Filtering

Filter blocks typically process the cursors to transform them, to smoothen their movements, etc.

The following filter blocks are currently available:
* **BoundingBoxFilter**: this block filters the cursors to reduce the tiny noisy movements that often occur even when not moving the point of contact on the touch surface. This is often the case using TUIO input on some touch tables for instance. The output cursors of this block are more stable. This can be a cheap (in terms of performance) alternative to a low-pass filter that would only allow movements of low frequency.
* **NoChangeFilter**: this block filters out events from the previous block by not triggering the sub-sequent blocks when the output event would be exactly the same as the previous output events. This removes, for instance, all STATIONARY events that are often triggered in touch frameworks. This blocks greatly reduces the number of events and therefore increase the overall performance.
* **InclusiveTouchTargetFilter**: this block filters out all the cursors that are not touching the specified touch targets. This block can be used, for instance, after a cursor-to-touch-target dispatcher and before gesture recognizers to make sure that gesture recognition is performed only on some touch targets.
* **ExclusiveTouchTargetFilter**: this block filters out all the cursors that are touch the specified touch targets. This block can be used, for instance, after a cursor-to-touch-target dispatcher and before gesture recognizers to make sure that gesture recognition is not done on every single touch target.
* **InclusiveUserFilter**: this block filters out all the cursors that are not performed by the specified users.
* **ExclusiveUserFilter**: this block filters out all the cursors that are performed by the specified users.

## Dispatching

Dispatch blocks associate the cursors to specific touchable targets on the screen. They are useful, for instance, when the input cursors are only generated per-device instead of per-touch-target or per-GUI-component. This is particularly the case of TUIO input.

The following dispatch blocks are currently available:
* **SimpleCursorToTouchTargetDispatcher**: this block dispatches cursors to pre-registered touch targets on the screen. It is not bound to any GUI framework.

The following dispatch blocks are expected in the future:
* _CursorToComponentDispatcher_: this block dispatches cursors to AWT/Swing components.
* _CursorToNodeDispatcher_: this block dispatches cursors to JavaFX nodes in a scene graph.
* _CursorToUserDispatcher_: this block dispatches cursors to different user based on the touch target of the screen they interact. This can be useful if your touch device cannot make the distinction between different users.

## Gesture recognition

Gesture recognition blocks generate GestureEvents when some gesture are recognized. Typically, one block recognizes only one gesture.

The following gesture recognition blocks are currently available:
* **TapRecognizer**: this block recognizes taps performed with a configurable number of fingers. This can be used, for instance, to action a button (touch target), to select an object on a map, etc.
* **DragRecognizer**: this block recognizes a drag gesture performed with a configurable number of fingers. This can be used, for instance, to drag an object (touch target) on the screen, to pan a map, etc.
* **PinchSpreadRecognizer**: this block recognizes a pinch/spread gesture performed with a configurable number of fingers. This can be used, for instance, to collapse/expand and object (touch target) on the screen, the zoom out/in a map, etc.

The following gesture recognition blocks are expected in the future:
* **RotateRecognizer**: this block recognizes rotations performed with a configurable number of fingers. This can be used, for instance, to rotate an object on a map, to rotate a map, etc.

# Example

To be continued...