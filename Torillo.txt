-- Francis Rey Torillo

-- Part 1: Data Modeling
-- 1. USERS Table: Stores all user profile and authentication data.

CREATE TABLE users (
    user_id          SERIAL PRIMARY KEY,
    username         VARCHAR(50) UNIQUE NOT NULL,          
    email            VARCHAR(255) UNIQUE NOT NULL,        
    password_hash    TEXT NOT NULL,                       
    display_name     VARCHAR(100),                         
    bio              VARCHAR(160),                         
    profile_pic_url  VARCHAR(255),
    created_at       TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    is_active        BOOLEAN DEFAULT TRUE
);

INSERT INTO users (username, email, password_hash, display_name, bio) VALUES
('SportsGuru', 'chris@analytics.com', '$2a$10$HASHED_PASS_1', 'Chris Analyst', 'In-depth NBA and F1 analysis. My predictions are usually right. '),
('GoalGetter_9', 'leo@football.net', '$2a$10$HASHED_PASS_2', 'Leo Striker', 'Fan of all things football (soccer). Always up for a debate. '),
('TouchdownTalk', 'maria@nfltalk.org', '$2a$10$HASHED_PASS_3', 'Maria Q.B.', 'NFL fanatic. Breaking down game film since 2020. '),
('TheRef_Voice', 'dan@officiating.io', '$2a$10$HASHED_PASS_4', 'Official Dan', 'Referee for local leagues. Tweeting about sportsmanship and controversial calls.');



-- 2. POSTS Table: Stores the primary content 

CREATE TABLE posts (
    post_id          SERIAL PRIMARY KEY,
    user_id          INT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE, 
    content          VARCHAR(280) NOT NULL,                                   
    media_url        VARCHAR(255),                                            
    created_at       TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO posts (user_id, content) VALUES
(1, 'The Lakers need to stop relying on the mid-range jumper and focus on transition scoring. Analytics support this! '),
(2, 'What a stunning goal by Bellingham last night! He''s the future of the sport, no question. Pure magic. '),
(3, 'Controversial take: The Chiefs'' defense is overrated this year. They''ll struggle against mobile QBs. Prove me wrong!'),
(1, 'Max Verstappen''s pace this weekend is unreal. Looks like another dominant win is on the cards. '),
(4, 'Reminder: The handball rule is still confusing for everyone. The intent matters less than the positioning. It is what it is. ');


CREATE INDEX idx_posts_user_id ON posts (user_id, created_at DESC);


-- 3. FOLLOWS Table: Manages the one-way follower/following relationships. 

CREATE TABLE follows (
    follower_id      INT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE, 
    following_id     INT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE, 
    created_at       TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (follower_id, following_id),                                  
    CHECK (follower_id != following_id)                                       
);


INSERT INTO follows (follower_id, following_id) VALUES
(2, 1), 
(3, 1), 
(1, 3), 
(4, 3), 
(4, 2); 


-- 4. LIKES Table: Records which user liked which post. 

CREATE TABLE likes (
    user_id          INT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    post_id          INT NOT NULL REFERENCES posts(post_id) ON DELETE CASCADE,
    created_at       TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, post_id)                                            
);


INSERT INTO likes (user_id, post_id) VALUES
(2, 1), 
(3, 1), 
(1, 2), 
(4, 3), 
(1, 5); 



-- 5. COMMENTS Table: Stores replies to posts.

CREATE TABLE comments (
    comment_id       SERIAL PRIMARY KEY,
    post_id          INT NOT NULL REFERENCES posts(post_id) ON DELETE CASCADE,
    user_id          INT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    content          VARCHAR(280) NOT NULL,
    created_at       TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);



INSERT INTO comments (post_id, user_id, content) VALUES
(1, 2, 'Totally agree, Chris. The data on efficiency is overwhelming, they need to adapt.'),
(3, 1, 'Interesting point, Maria! But they have the best defensive coordinator in the league, that compensates.'),
(5, 3, 'As a fan, I appreciate this honesty. We need better clarity on the pitch!');



CREATE INDEX idx_comments_post_id ON comments (post_id, created_at DESC);

-- Part 2: CRUD Operations Using SQL Procedures

-- 1. Procedure: Create a New Post 

CREATE OR REPLACE PROCEDURE create_post(
    _user_id    INT,
    _content    VARCHAR(280),
    _media_url  VARCHAR(255) DEFAULT NULL
)
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO posts (user_id, content, media_url)
    VALUES (_user_id, _content, _media_url);
END;
$$;

-- 2. Procedure: Follow a User 

CREATE OR REPLACE PROCEDURE follow_user(
    _follower_id     INT,
    _following_id    INT
)
LANGUAGE plpgsql
AS $$
BEGIN
    
    
    INSERT INTO follows (follower_id, following_id)
    VALUES (_follower_id, _following_id)
    ON CONFLICT (follower_id, following_id) DO NOTHING;
END;
$$;

-- 3. Function: Retrieve a User's Home Feed 

CREATE OR REPLACE FUNCTION get_user_feed(
    _user_id INT,
    _limit   INT DEFAULT 50,
    _offset  INT DEFAULT 0
)
RETURNS TABLE (
    post_id        INT,
    username       VARCHAR(50),
    content        VARCHAR(280),
    created_at     TIMESTAMP WITH TIME ZONE,
    likes_count    BIGINT,
    comments_count BIGINT
)
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY
    SELECT
        p.post_id,
        u.username,
        p.content,
        p.created_at,
        COUNT(DISTINCT l.user_id) AS likes_count,
        COUNT(DISTINCT c.comment_id) AS comments_count
    FROM
        posts p
    JOIN
        users u ON p.user_id = u.user_id
    LEFT JOIN
        likes l ON p.post_id = l.post_id
    LEFT JOIN
        comments c ON p.post_id = c.post_id
    
    WHERE
        p.user_id IN (
            SELECT following_id FROM follows WHERE follower_id = _user_id
        )
    OR
        p.user_id = _user_id 
    GROUP BY
        p.post_id, u.username, p.content, p.created_at
    ORDER BY
        p.created_at DESC
    LIMIT _limit
    OFFSET _offset;
END;
$$;




CALL create_post(
    _user_id := 3,
    _content := 'Just another test chirp from the command line!',
    _media_url := NULL
);


SELECT * FROM posts ORDER BY post_id DESC LIMIT 1;




CALL follow_user(
    _follower_id := 3,
    _following_id := 4
);


SELECT * FROM follows WHERE follower_id = 3 AND following_id = 4;




SELECT * FROM get_user_feed(
    _user_id := 2,
    _limit := 10,
    _offset := 0
);




SELECT * FROM users;
SELECT * FROM posts;
SELECT * FROM follows;
SELECT * FROM likes;
SELECT * FROM comments;