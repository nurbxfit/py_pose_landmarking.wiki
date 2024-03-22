```python
def calculate_pose_similarityV2(preset_chunk, video_chunk, max_distance_factor=DEFAULT_MAX_DISTANCE_FACTOR):
    
    total_distance = 0
    count = 0
    
    # Ensure both sets have the same number of frames
    min_length = min(len(preset_chunk), len(video_chunk))
    
    pose_landmark_indices = [0, 1, 2, 3, 4, 5, 6, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31]

    print(f'min_length:{min_length}')
    for i in range(min_length):
        frame1 = preset_chunk[i]
        frame2 = video_chunk[i]

        # Extract keypoints corresponding to pose landmarks
        pose_landmarks_frame1 = [frame1[i] for i in pose_landmark_indices]
        pose_landmarks_frame2 = [frame2[i] for i in pose_landmark_indices]

        if all(coord == [0, 0, 0] for coord in pose_landmarks_frame2):
           total_distance += 0
        else:
            # Calculate distance for each keypoint
            for kp1, kp2 in zip(pose_landmarks_frame1, pose_landmarks_frame2):
                distance = np.linalg.norm(np.array(kp1) - np.array(kp2))
                # print(f'distance:{distance}')
                total_distance += distance
                count += 1

    # print(f'total_distance:{total_distance}')
    # Calculate average distance
    average_distance = total_distance / count if count else float('inf')
    
    # Convert average distance to a similarity score from 0 to 100
    # The score is inversely proportional to the average distance
    # max_distance_factor determines the scaling; adjust based on expected distances in normalized keypoints
    similarity_score = max(0, 100 - (average_distance / max_distance_factor * 100))
    
    return similarity_score
```