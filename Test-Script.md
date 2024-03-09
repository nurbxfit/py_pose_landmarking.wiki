Test script to send video to the score api 
```python
import cv2
import requests
from tqdm import tqdm
import os 
import time
import io 
import numpy as np
import moviepy.editor as mp
import tempfile

# =================
# This script is a test script that simulate sending a chunks of 1 second 
# video to the score api to calculate the score
# ============

def upload_chunks(video_path, api_endpoints, chunk_duration_second = 1, save_chunks = False):
    cap = cv2.VideoCapture(video_path)

    if not cap.isOpened():
        raise RuntimeError('Failed to open video')
    
    fps = cap.get(cv2.CAP_PROP_FPS)

    frame_count = int (cap.get(cv2.CAP_PROP_FRAME_COUNT))
    frame_per_chunk = fps * chunk_duration_second
    total_chunks = int (frame_count/ (frame_per_chunk))

    
    current_frame = 0
    start_time = time.time() 

    with tqdm(desc="Sending chunks", unit=" chunks") as pbar:
        while cap.isOpened():
            chunk_frames = []
            for _ in range(int(frame_per_chunk)):
                ret,frame = cap.read()
                if not ret:
                    break
                chunk_frames.append(frame)

            if len(chunk_frames) == frame_per_chunk :
                # encode chunk
                chunk = convert_to_blob(chunk_frames,fps)
                # send the encoded frame to API 
                payload = {
                    'chunk_number': int(current_frame // frame_per_chunk),
                    'max_distance_factor': 1,
                    'type': 'cj'
                }

                files=[
                ('chunk',('file',chunk,'video/webm'))
                ]
                response = requests.request('POST',
                    url=api_endpoints,
                    data=payload,
                    files=files 
                    # data=encoded_frame.tobytes(), 
                    # headers=headers
                )
                print(response.text)
                if save_chunks:
                    save_chunk_locally(f'chunk_{current_frame//frame_per_chunk}.webm', chunk)
                current_frame += len(chunk_frames)

                # cap.set(cv2.CAP_PROP_POS_FRAMES, current_frame)
                pbar.update(1)
            if current_frame >= frame_count or not ret:
                break

            start_time +=chunk_duration_second

        cap.release()

def convert_to_blob(chunk_frames,fps):
    with tempfile.NamedTemporaryFile(suffix=".mp4", delete=False) as temp_file:
        clip = mp.ImageSequenceClip(chunk_frames, fps=fps)
        clip.write_videofile(temp_file.name, fps=fps)  # Write to temporary file

        with open(temp_file.name, 'rb') as f:
            chunk_data = f.read()

        os.remove(temp_file.name)  # Delete temporary file after reading

    return chunk_data

# save the file we send, just to verify that we send a valid data 
def save_chunk_locally(filename,chunk_data):
    save_folder_path = os.path.join('unit_test','chunks')
    os.makedirs(save_folder_path,exist_ok=True)
    save_file_path = os.path.join(save_folder_path,filename)
    with open(save_file_path,'wb') as f:
        f.write(chunk_data)
        print(f'saved chunk {filename} locally')



if __name__ == '__main__':
    video_path = os.path.join('preset','CJ_Video.mp4')
    api_endpoints = 'http://127.0.0.1:4444/upload-chunk'

    upload_chunks(video_path,api_endpoints, save_chunks=True)
```