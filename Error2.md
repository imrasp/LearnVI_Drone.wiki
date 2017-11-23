```
/home/odroid/workspace/VIDrone/src/VIORB/KeyFrame.cc:271:1: error: prototype for ‘ORB_SLAM2::KeyFrame::KeyFrame(ORB_SLAM2::Frame&, ORB_SLAM2::Map*, ORB_SLAM2::KeyFrameDatabase*, const vector_t&, ORB_SLAM2::KeyFra
me*)’ does not match any in class ‘ORB_SLAM2::KeyFrame’
 KeyFrame::KeyFrame(Frame &F, Map* pMap, KeyFrameDatabase* pKFDB, const IMUData::vector_t& vIMUData, KeyFrame* pPrevKF):
 ^
In file included from /home/odroid/workspace/VIDrone/src/VIORB/KeyFrame.cc:21:0:
/home/odroid/workspace/VIDrone/include/VIORB/KeyFrame.h:47:7: error: candidates are: ORB_SLAM2::KeyFrame::KeyFrame(ORB_SLAM2::KeyFrame&&)
 class KeyFrame
       ^
/home/odroid/workspace/VIDrone/include/VIORB/KeyFrame.h:47:7: error:                 ORB_SLAM2::KeyFrame::KeyFrame(const ORB_SLAM2::KeyFrame&)
/home/odroid/workspace/VIDrone/include/VIORB/KeyFrame.h:102:5: error:                 ORB_SLAM2::KeyFrame::KeyFrame(ORB_SLAM2::Frame&, ORB_SLAM2::Map*, ORB_SLAM2::KeyFrameDatabase*)
     KeyFrame(Frame &F, Map* pMap, KeyFrameDatabase* pKFDB);
     ^
/home/odroid/workspace/VIDrone/include/VIORB/KeyFrame.h:52:5: error:                 ORB_SLAM2::KeyFrame::KeyFrame(ORB_SLAM2::Frame&, ORB_SLAM2::Map*, ORB_SLAM2::KeyFrameDatabase*, ORB_SLAM2::IMUData::vector_t, O
RB_SLAM2::KeyFrame*)
     KeyFrame(Frame &F, Map* pMap, KeyFrameDatabase* pKFDB, IMUData::vector_t vIMUData, KeyFrame* pLastKF=NULL);

```