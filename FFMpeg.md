ffmpeg -framerate 60 -i frames_filtered\frame%04d.png -c:v libx264 -pix_fmt yuv420p -crf 24 out.mp4
